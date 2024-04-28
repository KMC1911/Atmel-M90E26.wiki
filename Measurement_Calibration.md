```
// 16進制轉10進制
int combineBytes(int bytes, ...)
{
    va_list args;
    va_start(args, bytes);
    int result = 0;
    for (int i = 0; i < bytes; i++)
    {
        int byte = va_arg(args, int);
        result = (result * 256) + byte;
    }

    va_end(args);
    return result;
}

void spi_meter_read_energy()
{
    int speed = 1 * 1000 * 1000;
    int len = 3;
    int read_len = 2;
    char route[] = "/dev/spidev0.0";

    uint8_t *ret;
    uint8_t write_AdjStart[len] = {0x30, 0x87, 0x65};
    uint8_t AdjStart_res[1] = {0xB0};

    uint8_t voltage[1] = {0xC9};
    uint8_t write_Ugain[len] = {0x31, 0x30, 0xBC};
    uint8_t Ugain_res[1] = {0xB1};

    uint8_t current[1] = {0xC8};
    uint8_t write_Igain[len] = {0x32, 0x57, 0x22};
    uint8_t Igain_res[1] = {0xB2};

    // turn 30H into 8765mode
    spi_recive(route, speed, write_AdjStart, len, 0);
    ret = spi_recive(route, speed, AdjStart_res, 1, read_len);
    printf("AdjStart_res[0] : 0x%2x\n\r", ret[0]);
    printf("AdjStart_ret[1] : 0x%2x\n\r", ret[1]);

    // read voltage
    ret = spi_recive(route, speed, voltage, 1, read_len);
    printf("Voltage ret[0] : 0x%2x\n\r", ret[0]);
    printf("Voltage ret[1] : 0x%2x\n\r", ret[1]);

    int data = combineBytes(2, ret[0], ret[1]);
    data = data / 100;
    printf("voltage : %d V\n\r", data);

    // read current
    ret = spi_recive(route, speed, current, 1, read_len);
    printf("Current ret[0] : 0x%2x\n\r", ret[0]);
    printf("Current ret[1] : 0x%2x\n\r", ret[1]);

    int data2 = combineBytes(2, ret[0], ret[1]);
    double data3 = (double)data2;
    data3 = data3 / 1000;
    printf("current : %.2f A\n\r", data3);
}
```
