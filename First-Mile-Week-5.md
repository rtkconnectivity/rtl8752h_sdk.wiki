# First Mile Week 5

Welcome to week 5, the final part of our journey with the RTL8752H. This week, we're going to talk about DLPS, which stands for Deep Low Power Sleep. We're going to showcase how you would go about adding DLPS to your own projects.

The RTL8752H is a Bluetooth Low Energy (BLE) microcontroller that supports various power modes to optimize battery life. One of the most effective power-saving modes is DLPS, which significantly reduces power consumption when the device is idle but can still quickly wake up to respond to events.

## Understanding DLPS on RTL8752H

Before we start, let's understand what DLPS lets us do. DLPS allows the MCU to enter a low-power state while maintaining the ability to wake up via:

- External GPIO interrupts (wakeup pins)
- UART activity
- Timer events
- BLE connection events

When entering DLPS, the system must:

1. Save peripheral states
2. Configure wakeup sources
3. Switch GPIO pins to the appropriate mode
4. Restore everything on wakeup

Now let's go over the specific steps to add DLPS support.

First, we need to enable DLPS in the board configuration:

```c
// Enable DLPS
#define DLPS_EN                         1

// Enable SPI0 DLPS support
#define USE_SPI0_DLPS                   1

// Define wakeup pin (using existing button pin)
#define DLPS_WAKEUP_PIN                GPIO_BTN_PIN
```

Next, we need to update the SPI driver to support DLPS. The SPI driver needs DLPS callback functions to properly save and restore state when entering and exiting DLPS. We'll need to add these to `src/sample/io_sample/SPI/Interrupt/io_spi.c` and `io_spi.h`:

```c
// Global flag to control DLPS entry permission
PMCheckResult IO_SPI_DLPS_Enter_Allowed = PM_CHECK_FAIL;

// Called before entering DLPS
void io_spi_dlps_enter(void)
{
    // Switch SPI pins to software mode
    Pad_ControlSelectValue(SPI0_SCK_PIN, PAD_SW_MODE);
    Pad_ControlSelectValue(SPI0_MOSI_PIN, PAD_SW_MODE);
    Pad_ControlSelectValue(SPI0_MISO_PIN, PAD_SW_MODE);
    Pad_ControlSelectValue(SPI0_CS_PIN, PAD_SW_MODE);
}

// Called after exiting DLPS
void io_spi_dlps_exit(void)
{
    // Restore SPI pins to pinmux mode
    Pad_ControlSelectValue(SPI0_SCK_PIN, PAD_PINMUX_MODE);
    Pad_ControlSelectValue(SPI0_MOSI_PIN, PAD_PINMUX_MODE);
    Pad_ControlSelectValue(SPI0_MISO_PIN, PAD_PINMUX_MODE);
    Pad_ControlSelectValue(SPI0_CS_PIN, PAD_PINMUX_MODE);
}

// Check if DLPS is allowed
PMCheckResult io_spi_dlps_check(void)
{
    return IO_SPI_DLPS_Enter_Allowed;
}
```

Key points:
- DLPS is blocked during active SPI communication (PM_CHECK_FAIL)
- DLPS is allowed after SPI operations complete (PM_CHECK_PASS)
- GPIO pins are switched between pinmux mode and software mode

Now for the main application updates in `src/sample/io_sample/SPI/Interrupt/ble_peripheral/main.c`. We need to add DLPS initialization in the power manager:

```c
void pwr_mgr_init(void)
{
#if DLPS_EN
    // Register DLPS check callback
    if (false == dlps_check_cb_reg(io_spi_dlps_check))
    {
        APP_PRINT_ERROR0("Error: dlps_check_cb_reg(io_spi_dlps_check) failed!");
    }

    // Register enter/exit callbacks
    DLPS_IORegUserDlpsEnterCb(io_spi_dlps_enter);
    DLPS_IORegUserDlpsExitCb(io_spi_dlps_exit);

    // Initialize DLPS system
    DLPS_IORegister();
    lps_mode_set(PLATFORM_DLPS_PFM);

    // Configure wakeup pin (button on P3_3)
    System_WakeUpPinEnable(DLPS_WAKEUP_PIN, PAD_WAKEUP_POL_LOW, 0, 0);
#else
    lps_mode_set(PLATFORM_ACTIVE);
#endif
}
```

We also need to add a wakeup handler:

```c
void System_Handler(void)
{
    if (System_WakeUpInterruptValue(DLPS_WAKEUP_PIN) == SET)
    {
        System_WakeUpPinDisable(DLPS_WAKEUP_PIN);
        Pad_ClearWakeupINTPendingBit(DLPS_WAKEUP_PIN);
        IO_SPI_DLPS_Enter_Allowed = PM_CHECK_FAIL;
    }
}
```

Finally, we need to update the Keil project file to add the required source files and libraries:

- `rtl876x_io_dlps.c` - DLPS driver
- `lowerstack.lib` - Power management functions

Now let's bring it all together and explain how it works.

First, we have the **Entry Sequence**:

1. System checks if DLPS is allowed via `io_spi_dlps_check()`
2. If allowed, `io_spi_dlps_enter()` is called to configure pins
3. SPI pins are switched from pinmux mode to software mode
4. System enters DLPS

Next, to wake it up, we have the **Exit Sequence**:

1. Button press triggers wakeup interrupt
2. `System_Handler()` clears the flag to prevent immediate re-entry
3. `io_spi_dlps_exit()` restores SPI pins to pinmux mode
4. Normal operation resumes

## Testing Considerations

When testing DLPS implementation:

1. Measure current consumption in active vs DLPS mode
2. Verify wakeup response time
3. Test with active BLE connections
4. Ensure SPI communication works correctly after wakeup

## Closing Thoughts

To add DLPS support to your project, it requires:

1. Enabling DLPS in board configuration
2. Implementing peripheral-specific enter/exit callbacks
3. Registering callbacks in the main application
4. Adding required source files and libraries

The result is significantly reduced power consumption when the device is idle, which is essential for battery-powered applications. And that's a wrap for our 5-week series on the RTL8752H! We hope this gives you a good foundation for building your own IoT projects.