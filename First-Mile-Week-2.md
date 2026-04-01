# First Mile Week 2

For the first actual week, we'll be doing a project that everyone is probably familiar with, "Hello World".

Ok, but in actuality, for this project, we'll be writing the text "hello world" to an e-paper through SPI. So, for this project, we'll need to know a bit about how to properly set up the peripherals.

For resources, we'll be using this e-paper you can find on Amazon. It's waveshare's 2.13 inch e-paper, but any other size should still work, as the principles are still the same:

<https://waveshare.com/wiki/2.13inch_e-Paper_HAT_Manual>

And we're also going to need our SDK, that you can later get on GitHub. For now, it's on our website here:

<https://www.realmcu.com/en/Home/Products/RTL8752H-Series>

The website will also have the documentation for the SPI and GPIO functions that I'll be using, so I suggest checking that if you want to follow along.

<https://docs.realmcu.com/sdk/rtl8752h/common/en/latest/index.html>

So a bit about this e-paper. Waveshare's e-paper uses the SPI peripheral to send commands or data over. So there's a data in (DIN), clock (CLK), and chip select (CS) pin that we'll need to connect to. These will connect to our master out slave in (MOSI), clock (CLK) and chip select (CS) pin respectively. Then there's a DC or data control chip, which we'll need to tell the e-paper when we're sending commands or data. There's a reset (RST) pin that we can write to, to reset the board, and a busy (BUSY) pin we'll have to read from to make sure that the board isn't busy when we're writing to it. Lastly, there's VCC and GND for power.

Overall, things are quite simple. For the code, we'll be using one of the SPI demo projects as a base and then porting over the necessary parts from waveshare's demo that can be found on their manual website. While it's possible to write everything from scratch, their demo properly showcases what registers need to be written to the e-paper.

For this project, I'll be using the SPI Interrupt project as the base, which can be found in: `\board\evb\io_sample\SPI\Interrupt`. And we'll be porting over the waveshare's e-paper code for the STM32, as it's already in C, which saves us some time.

First, we'll take a look at what we'll have to rewrite, to make work with the RTL8752H.

```c
int DEV_Module_Init(void)
{
    DEV_Digital_Write(EPD_DC_PIN, 0);
    DEV_Digital_Write(EPD_CS_PIN, 0);
    DEV_Digital_Write(EPD_PWR_PIN, 1);
    DEV_Digital_Write(EPD_RST_PIN, 1);
    return 0;
}

void DEV_Module_Exit(void)
{
    DEV_Digital_Write(EPD_DC_PIN, 0);
    DEV_Digital_Write(EPD_CS_PIN, 0);

    // close 5V
    DEV_Digital_Write(EPD_PWR_PIN, 0);
    DEV_Digital_Write(EPD_RST_PIN, 0);
}
```

When we start and stop, we're going to need these two functions. All they are going to do is properly set those pins that I was mentioning earlier. Speaking of those pins, they're all going to have to be initialized before we actually use them.

```c
void MX_GPIO_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStruct = {0};

    /* GPIO Ports Clock Enable */
    __HAL_RCC_GPIOA_CLK_ENABLE();

    /* Configure GPIO pin Output Level */
    HAL_GPIO_WritePin(GPIOA, RST_Pin|DC_Pin|SPI_CS_Pin|PWR_Pin, GPIO_PIN_RESET);

    /* Configure GPIO pins : PAPin PAPin PAPin PAPin */
    GPIO_InitStruct.Pin = RST_Pin|DC_Pin|SPI_CS_Pin|PWR_Pin;
    GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
    GPIO_InitStruct.Pull = GPIO_NOPULL;
    GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
    HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);

    /* Configure GPIO pin : PtPin */
    GPIO_InitStruct.Pin = BUSY_Pin;
    GPIO_InitStruct.Mode = GPIO_MODE_INPUT;
    GPIO_InitStruct.Pull = GPIO_NOPULL;
    HAL_GPIO_Init(BUSY_GPIO_Port, &GPIO_InitStruct);
}

void MX_SPI1_Init(void)
{
    /* USER CODE BEGIN SPI1_Init 0 */

    /* USER CODE END SPI1_Init 0 */

    /* USER CODE BEGIN SPI1_Init 1 */

    /* USER CODE END SPI1_Init 1 */
    hspi1.Instance = SPI1;
    hspi1.Init.Mode = SPI_MODE_MASTER;
    hspi1.Init.Direction = SPI_DIRECTION_2LINES;
    hspi1.Init.DataSize = SPI_DATASIZE_8BIT;
    hspi1.Init.CLKPolarity = SPI_POLARITY_LOW;
    hspi1.Init.CLKPhase = SPI_PHASE_1EDGE;
    hspi1.Init.NSS = SPI_NSS_SOFT;
    hspi1.Init.BaudRatePrescaler = SPI_BAUDRATEPRESCALER_64;
    hspi1.Init.FirstBit = SPI_FIRSTBIT_MSB;
    hspi1.Init.TIMode = SPI_TIMODE_DISABLE;
    hspi1.Init.CRCCalculation = SPI_CRCCALCULATION_DISABLE;
    hspi1.Init.CRCPolynomial = 10;
    if (HAL_SPI_Init(&hspi1) != HAL_OK)
    {
        Error_Handler();
    }
    /* USER CODE BEGIN SPI1_Init 2 */

    /* USER CODE END SPI1_Init 2 */
}
```

Looking through their initialization settings can give us an easy baseline to work with. So, let's start. To begin working on this, I'm going to use the Keil project in the /mdk folder.

First things first, we're going to need to define what these pins are. We're going to need to go to board.h and add the pins we need. The SPI pins are already defined because this is a SPI demo project, but we're going to need additional GPIO pins. Here, we're going to define them as so:

```c
/* GPIO pin define */
#define GPIO_DC_PIN              P3_2
#define GPIO_RST_PIN              P2_2
#define GPIO_BUSY_PIN             P2_3
#define GPIO_PWR_PIN              P2_4

#define DC_PIN                    GPIO_GetPin(GPIO_DC_PIN)
#define RST_PIN                   GPIO_GetPin(GPIO_RST_PIN)
#define BUSY_PIN                  GPIO_GetPin(GPIO_BUSY_PIN)
#define PWR_PIN                   GPIO_GetPin(GPIO_PWR_PIN)
```

Next, we're going to have to initialize the pin settings. I'm going to do this in main.c, but we're going to need the proper headers for this, so add these headers to main:

```c
#include "rtl876x_gpio.h"
#include "rtl876x_pinmux.h"
#include "rtl876x_rcc.h"
```

Now, it's time to do the proper GPIO initialization:

```c
void board_gpio_init(void)
{
    Pad_Config(GPIO_DC_PIN, PAD_PINMUX_MODE, PAD_IS_PWRON, PAD_PULL_DOWN, PAD_OUT_ENABLE, PAD_OUT_HIGH);
    Pad_Config(GPIO_RST_PIN, PAD_PINMUX_MODE, PAD_IS_PWRON, PAD_PULL_DOWN, PAD_OUT_ENABLE, PAD_OUT_HIGH);
    Pad_Config(GPIO_BUSY_PIN, PAD_PINMUX_MODE, PAD_IS_PWRON, PAD_PULL_NONE, PAD_OUT_DISABLE, PAD_OUT_HIGH);
    Pad_Config(GPIO_PWR_PIN, PAD_PINMUX_MODE, PAD_IS_PWRON, PAD_PULL_DOWN, PAD_OUT_ENABLE, PAD_OUT_HIGH);

    Pinmux_Config(GPIO_DC_PIN, DWGPIO);
    Pinmux_Config(GPIO_RST_PIN, DWGPIO);
    Pinmux_Config(GPIO_BUSY_PIN, DWGPIO);
    Pinmux_Config(GPIO_PWR_PIN, DWGPIO);
}
```

First, we're going to have to setup pad with pad_config. The only key takeaway here, is that we're setting most of them to output.

```c
void gpio_init(void)
{
    RCC_PeriphClockCmd(APBPeriph_GPIO, APBPeriph_GPIO_CLOCK, ENABLE);

    GPIO_InitTypeDef GPIO_InitStruct;
    GPIO_StructInit(&GPIO_InitStruct);
    GPIO_InitStruct.GPIO_Pin    = DC_PIN;
    GPIO_InitStruct.GPIO_Mode   = GPIO_Mode_OUT;
    GPIO_InitStruct.GPIO_ITCmd  = DISABLE;
    GPIO_Init(&GPIO_InitStruct);

    GPIO_InitStruct.GPIO_Pin    = RST_PIN;
    GPIO_Init(&GPIO_InitStruct);

    GPIO_InitStruct.GPIO_Pin    = PWR_PIN;
    GPIO_Init(&GPIO_InitStruct);

    GPIO_InitStruct.GPIO_Pin    = BUSY_PIN;
    GPIO_InitStruct.GPIO_Mode   = GPIO_Mode_IN;

    GPIO_Init(&GPIO_InitStruct);
}
```

And here is where we configure the pins. We don't need an interrupt, so we're going to DISABLE it, and BUSY_PIN is set to read in. We can add these functions to board_init(), so they'll get properly initialized at the start:

```c
void board_init(void)
{
    board_gpio_init();
    gpio_init();
    board_spi_init();
}
```

Now with the GPIO pins initialized, this is going to let us use these pins to start and stop the e-paper. It should look as so:

```c
int epaper_start(void)
{
    GPIO_ResetBits(DC_PIN);
    GPIO_SetBits(PWR_PIN);
    GPIO_SetBits(RST_PIN);
    return 0;
}

static void epaper_exit(void)
{
    GPIO_ResetBits(DC_PIN);
    GPIO_ResetBits(PWR_PIN);
    GPIO_ResetBits(RST_PIN);
}
```

The naming convention is obviously different, but ResetBits() will set the pin to 0, and SetBits() will set the bit to 1. We won't be worrying about the CS pin, since the SPI will handle that naturally.

Our next problem is the SPI initialization. The board_spi_init() function is fine, as we don't really have to mess with the pad setup, but we're going to have to make changes to driver_spi_init().

```c
void driver_spi_init(void)
{
    RCC_PeriphClockCmd(APBPeriph_SPI0, APBPeriph_SPI0_CLOCK, ENABLE);

    SPI_InitTypeDef  SPI_InitStruct;
    SPI_StructInit(&SPI_InitStruct);

    SPI_InitStruct.SPI_Direction   = SPI_Direction_TxOnly;
    SPI_InitStruct.SPI_Mode        = SPI_Mode_Master;
    SPI_InitStruct.SPI_DataSize    = SPI_DataSize_8b;
    SPI_InitStruct.SPI_CPOL        = SPI_CPOL_Low;
    SPI_InitStruct.SPI_CPHA        = SPI_CPHA_1Edge;
    SPI_InitStruct.SPI_BaudRatePrescaler  = 64;
    SPI_InitStruct.SPI_FrameFormat = SPI_Frame_Motorola;

    SPI_Init(SPI0, &SPI_InitStruct);
    SPI_Cmd(SPI0, ENABLE);
}
```

We don't need interrupts, so we can remove that. For timing, we need to set CPOL to low, and CPHA to 1 edge. Our settings should look pretty similar to what the SPI driver settings for the STM32.

Next are the two most important functions: SendCommand() and SendData(). All we have to do is first set the correct DC pin and then send the information through SPI. It should look like this:

```c
static void epaper_sendcommand(uint8_t reg)
{
    GPIO_ResetBits(DC_PIN);
    uint8_t data_buf[] = {reg};
    SPI_SendBuffer(SPI0, data_buf, sizeof(data_buf));
}

static void epaper_senddata(uint8_t data)
{
    GPIO_SetBits(DC_PIN);
    uint8_t data_buf[] = {data};
    SPI_SendBuffer(SPI0, data_buf, sizeof(data_buf));
}
```

The last big thing to add is reading the BUSY pin. Once again, this should be pretty straightforward. We just need to read the BUSY pin, and if it's busy, we wait 10ms before checking again.

```c
static void epaper_readbusy(void)
{
    // Debug
    APP_PRINT_INFO0("e-Paper busy\r\n");
    while(1)
    {
        if(GPIO_ReadInputDataBit(GPIO_GetPin(BUSY_PIN)) == 0)
        {
            break;
        }
        os_delay(10);
    }
    os_delay(10);
    // Debug
    APP_PRINT_INFO0("e-Paper busy release\r\n");
}
```

Now that we have the ability to send commands or data, and the ability to readbusy, everything else can be copied over with minimal issues. Let's go over the small changes that we'll have to make to get things to work.

Our chip uses FreeRTOS. We have added an os interface to make things easy to incorporate. There's two functions that we're only really concerned about for this project. The first is os_delay to replace DEV_Delay_ms, which requires including os_sched.h, and the other is memory allocation with os_mem_alloc() and os_mem_free(), which requires including os_mem.h.

Next is debugging, which can be done by first adding our trace.h header file. Afterwards, you can use the function APP_PRINTx(), where x is the amount of additional arguments you want to print out using a format specifier. For example:

```c
APP_PRINT_INFO2("Epaper height: %d, Epaper width: %d", EPAPER_HEIGHT, EPAPER_WIDTH);
```

With this, all the necessary driver functions should be easily implemented. Next, for the test itself, as long as you port over GUI_Paint, and other related image related files such as the fonts and ImageData from the waveshare project, there should be no real issue with the e-paper test function.

Of course, what is the whole point in making an e-paper "hello world" project, without actually printing out "hello world". I made the modification to the waveshare demo to print "hello world" instead of "waveshare", but the choice is yours to print whatever you really like:

```c
Paint_DrawLine(45, 15, 45, 55, BLACK, DOT_PIXEL_1X1, LINE_STYLE_DOTTED);
Paint_DrawLine(25, 35, 70, 35, BLACK, DOT_PIXEL_1X1, LINE_STYLE_DOTTED);
Paint_DrawCircle(45, 35, 20, BLACK, DOT_PIXEL_1X1, DRAW_FILL_EMPTY);
Paint_DrawCircle(110, 35, 20, WHITE, DOT_PIXEL_1X1, DRAW_FILL_FULL);

Paint_DrawString_EN(120, 15, "hello world", &Font16, BLACK, WHITE);
Paint_DrawNum(140, 40, 123456789, &Font16, BLACK, WHITE);
```

Finally, add the e-paper test function to spi_demo(), so when the system initializes, it'll run the e-paper test.

```c
void spi_demo(void)
{
    epaper_test();
}
```

With that, all that's left is to compile, flash the image and then run it. Let's see what happens after it runs:

And there we go, hello world. Now that wasn't too bad was it.