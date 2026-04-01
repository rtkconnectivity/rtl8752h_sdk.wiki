# First Mile Week 4

Welcome to week 4, the next part of our journey with the RTL8752H. This week, we're talking about an I2C temperature sensor. The one I bought is the BMP80 from Amazon, but any I2C temperature sensor should do the trick. For this week's project, it'll be simple. While we can read several different things from the BMP80, we'll only be reading temperature. For this project, I'll be using the SelfTest in `board/io_sample/I2C/Self_Test`. The SelfTest is designed to create a Master and Slave I2C, and demonstrates how to communicate between them. We'll use the project to read/write from the Master I2C.

To modify the driver, we'll need to create 3 specific I2C read/write functions, read16, read8, write8. These read/write functions require you to first write 1 byte before being able to perform your instruction. We'll be using the predefined I2C_MasterRead and I2C_MasterWrite to replace the read/write functions in the driver.

```c
uint16_t read16(uint8_t a) {
    uint8_t retbuf[2];
    uint16_t ret;

    // send 1 byte, reset i2c, read 2 bytes
    // we could typecast uint16_t as uint8_t array but would need to ensure proper
    // endianness
    // i2c_dev->write_then_read(&a, 1, retbuf, 2, true);
    I2C_MasterWrite(I2C0, &a, 1);
    I2C_MasterRead(I2C0, retbuf, 2);
    // write_then_read uses uint8_t array
    ret = retbuf[1] | (retbuf[0] << 8);

    return ret;
}

void write8(uint8_t a, uint8_t d) {
    // send d prefixed with a (a d [stop])
    // i2c_dev->write(&d, 1, true, &a, 1);
    I2C_MasterWrite(I2C0, &a, 1);
    I2C_MasterWrite(I2C0, &d, 1);
}

uint8_t read8(uint8_t a) {
    uint8_t ret;

    // send 1 byte, reset i2c, read 1 byte
    I2C_MasterWrite(I2C0, &a, 1);
    I2C_MasterRead(I2C0, &ret, 1);

    return ret;
}
```

From this point, the necessary functions to begin reading the temperature are made. First we have to read the calibration values, which we do in begin_bmp(). Afterwards, we can read rawTemperature, and once we convert it, we can get the real temperature.

```c
int32_t computeB5(int32_t UT) {
    int32_t X1 = (UT - (int32_t)ac6) * ((int32_t)ac5) >> 15;
    int32_t X2 = ((int32_t)mc << 11) / (X1 + (int32_t)md);
    return X1 + X2;
}

bool begin_bmp() {
    uint8_t read_value = read8(0xD0);
    DBG_DIRECT("read_value = %x", read_value);

    if (read_value != 0x55)
        return false;

    /* read calibration data */
    ac1 = read16(BMP085_CAL_AC1);
    ac2 = read16(BMP085_CAL_AC2);
    ac3 = read16(BMP085_CAL_AC3);
    ac4 = read16(BMP085_CAL_AC4);
    ac5 = read16(BMP085_CAL_AC5);
    ac6 = read16(BMP085_CAL_AC6);

    b1 = read16(BMP085_CAL_B1);
    b2 = read16(BMP085_CAL_B2);

    mb = read16(BMP085_CAL_MB);
    mc = read16(BMP085_CAL_MC);
    md = read16(BMP085_CAL_MD);

    DBG_DIRECT("ac1 = %d", ac1);
    DBG_DIRECT("ac2 = %d", ac2);
    DBG_DIRECT("ac3 = %d", ac3);
    DBG_DIRECT("ac4 = %d", ac4);
    DBG_DIRECT("ac5 = %d", ac5);
    DBG_DIRECT("ac6 = %d", ac6);

    DBG_DIRECT("b1 = %d", b1);
    DBG_DIRECT("b2 = %d", b2);

    DBG_DIRECT("mb = %d", mb);
    DBG_DIRECT("mc = %d", mc);
    DBG_DIRECT("md = %d", md);

    return true;
}

uint16_t readRawTemperature(void) {
    write8(BMP085_CONTROL, BMP085_READTEMPCMD);
    os_delay(5);
    return read16(BMP085_TEMPDATA);
}

float readTemperature(void) {
    int32_t UT, B5; // following ds convention
    float temp;

    UT = readRawTemperature();
    B5 = computeB5(UT);
    temp = (B5 + 8) >> 4;
    temp /= 10;
    return temp;
}
```

What's important is that we need to delay writing the register to reading the actual temperature data by 5 milliseconds. For that, we will need os_delay, but in order to use os_delay, we'll need to start the os_scheduler. Starting the os_scheduler requires calling os_sched_start(), so we'll need to create a task to run the demo that we're planning.

```c
os_task_create(&demo_task_handle, "app", i2c_demo, 0, 256*10, 3);

void i2c_demo(void *p_param)
{
    /* I2C master write */
    uint8_t write_data[TransferLength];

    for (uint8_t i = 0; i < TransferLength; i++)
    {
        write_data[i] = i;
    }

    while(!begin_bmp())
    {
        DBG_DIRECT("Failed to connect to BMP80");
        // os_delay(10);
    }

    // while(true)
    for(int i = 0; i < 100; i++)
    {
        float temp = readTemperature();
        DBG_DIRECT("Temperature read: %f", temp);
        os_delay(3000);
    }
}
```

Now with the ability to read temperature, we can integrate it with the e-paper. But for now, we'll just end here.