# First Mile Week 3

Last week, we quickly covered a lot about two peripherals, SPI and GPIO. So, this week, I want to cover more about our GPIO interface. To begin, the RTL8752H has 26 GPIO pins that can be configured to input or output. While you could poll a pin and constantly read its value, you could also have an interrupt triggered, which is what I'll demonstrate today.

For this specific evaluation board of the RTL8752H that you can find on Amazon, there is a button that connects to the P3_3 pin. When pressed, it goes to active low. Therefore, we can easily configure this pin to do something we want when pressed.

In this example, we are going to use the input_key demo project in `board\evb\io_sample\GPIO\Input_key` as a baseline. Everything that we're interested in using can be ported into the previous project.

Once again, the first step will be to see what the pins that you need to define are:

```c
#define KEY0                        P3_3
#define GPIO_INPUT_PIN_0            KEY0
#define GPIO_PIN_INPUT              GPIO_GetPin(GPIO_INPUT_PIN_0)
#define GPIO_PIN_INPUT_IRQN         GPIO27_IRQn
#define GPIO_Input_Handler          GPIO27_Handler
```

Note, it's important to use GPIO27 for the IRQn and the Handler for pin P3_3, otherwise, the button won't trigger.

Like before, we'll have to configure Pad and set up GPIO initialization settings. But this time, since we're using an interrupt, we'll need to set up the NVIC.

```c
/**
 * @brief  Initialization of pinmux settings and pad settings.
 * @param  No parameter.
 * @return void
 */
void board_gpio_init(void)
{
    Pad_Config(GPIO_INPUT_PIN_0, PAD_PINMUX_MODE, PAD_IS_PWRON, PAD_PULL_UP, PAD_OUT_DISABLE,
               PAD_OUT_HIGH);

    Pinmux_Config(GPIO_INPUT_PIN_0, DWGPIO);
}

/**
 * @brief  Initialize GPIO peripheral.
 * @param  No parameter.
 * @return void
 */
void driver_gpio_init(void)
{
    APP_PRINT_INFO0("driver_gpio_init");
    /* Initialize GPIO peripheral */
    RCC_PeriphClockCmd(APBPeriph_GPIO, APBPeriph_GPIO_CLOCK, ENABLE);

    GPIO_InitTypeDef GPIO_InitStruct;
    GPIO_StructInit(&GPIO_InitStruct);
    GPIO_InitStruct.GPIO_Pin        = GPIO_PIN_INPUT;
    GPIO_InitStruct.GPIO_Mode       = GPIO_Mode_IN;
    GPIO_InitStruct.GPIO_ITCmd      = ENABLE;
    GPIO_InitStruct.GPIO_ITTrigger  = GPIO_INT_Trigger_EDGE;
    GPIO_InitStruct.GPIO_ITPolarity = GPIO_INT_POLARITY_ACTIVE_LOW;
    GPIO_InitStruct.GPIO_ITDebounce = GPIO_INT_DEBOUNCE_ENABLE;
    GPIO_InitStruct.GPIO_DebounceTime = 10; /* unit:ms, can be 1~64 ms */
    GPIO_Init(&GPIO_InitStruct);

    GPIO_MaskINTConfig(GPIO_PIN_INPUT, ENABLE);
    GPIO_INTConfig(GPIO_PIN_INPUT, ENABLE);
    GPIO_ClearINTPendingBit(GPIO_PIN_INPUT);
    GPIO_MaskINTConfig(GPIO_PIN_INPUT, DISABLE);

    NVIC_InitTypeDef NVIC_InitStruct;
    NVIC_InitStruct.NVIC_IRQChannel = GPIO_PIN_INPUT_IRQN;
    NVIC_InitStruct.NVIC_IRQChannelPriority = 3;
    NVIC_InitStruct.NVIC_IRQChannelCmd = ENABLE;
    NVIC_Init(&NVIC_InitStruct);
}
```

Now since we have everything setup, we can set our interrupt handler. When the button gets pressed, this interrupt handler will get called. Here, we'll clear the interrupt bit, so we can handle future interrupts.

```c
void GPIO_Input_Handler(void)
{
    GPIO_INTConfig(BTN_PIN, DISABLE);
    GPIO_MaskINTConfig(BTN_PIN, ENABLE);

    T_IO_MSG int_gpio_msg;

    int_gpio_msg.type = IO_MSG_TYPE_GPIO;
    int_gpio_msg.subtype = 0;
    if (false == app_send_msg_to_apptask(&int_gpio_msg))
    {
        APP_PRINT_ERROR0("[io_gpio] GPIO_Input_Handler: Send int_gpio_msg failed!");
        // Add user code here!
        epaper_clear_image();
        GPIO_ClearINTPendingBit(BTN_PIN);
        return;
    }

    GPIO_ClearINTPendingBit(BTN_PIN);
    GPIO_MaskINTConfig(BTN_PIN, DISABLE);
    GPIO_INTConfig(BTN_PIN, ENABLE);
}
```

If you notice, the interrupt calls app_send_msg_to_apptask(). This is so instead of handling whatever action you want in the interrupt handler, we create another task that will run concurrently. Of course that means whatever you want your interrupt handler to do is somewhere else then. We can find this in app.c:

```c
void app_handle_io_msg(T_IO_MSG io_msg)
{
    uint16_t msg_type = io_msg.type;

    switch (msg_type)
    {
    case IO_MSG_TYPE_BT_STATUS:
        {
            app_handle_gap_msg(&io_msg);
        }
        break;
#if F_BT_ANCS_CLIENT_SUPPORT
    case IO_MSG_TYPE_ANCS:
        {
            ancs_handle_msg(&io_msg);
        }
        break;
#endif
    case IO_MSG_TYPE_GPIO:
        {
            APP_PRINT_INFO0("[app] app_handle_io_msg: GPIO input msg.");
            // Add user code here!
        }
        break;
    default:
        break;
    }
}
```

This is where our GPIO message gets received. As you can see, the app handler is also configured to handle other kinds of messages, like BT messages, but we're only interested in the GPIO message right now. Here, you can use the previously ported over e-paper functions to draw something if you wanted to.