## Measurement Calibration Start Command

<table>
    <tr >
        <th colspan ="3" >Address: 30H / Type: Read or Write / Default Value: 6886H</th>
    </tr>
    <tr>
        <td colspan="3"><img src="https://github.com/KMC1911/Atmel-M90E26/blob/main/Pictures/SoftwareReset.PNG" /></td>
    </tr>
    <tr>
        <td>Bit</td><td>Name</td><td>Description</td>
    </tr>
    <tr>
        <td>15-0</td><td>AdjStart[15:0]</td><td>測量校準啟動指令<br>
6886H：上電值。無測量。<br>
5678H：測量校準啟動指令。將5678H寫入此寄存器後，寄存器31H-3AH恢復到上電值。M90E26開始進行測量，無論診斷的正確性如何。AdjErr[1:0]位元（SysStatus，01H）未設置，IRQ引腳不報告任何中斷。<br>
8765H：檢查31H-3AH寄存器的正確性。如果正確，進行正常測量。如果不正確，禁用測量功能，設置AdjErr[1:0]位元（SysStatus，01H），並且IRQ引腳報告中斷。<br>
其他：無測量。設置AdjErr[1:0]位元（SysStatus，01H），並且IRQ引腳報告中斷。 </td>
    </tr>
</table>

## Software Reset 軟體重置

<table>
    <tr >
        <th colspan ="3" >Address: 00H / Type: Write / Default Value: 0000H</th>
    </tr>
    <tr>
        <td colspan="3"><img src="https://github.com/KMC1911/Atmel-M90E26/blob/main/Pictures/SoftwareReset.PNG" /></td>
    </tr>
    <tr>
        <td>Bit</td><td>Name</td><td>Description</td>
    </tr>
    <tr>
        <td>15-0</td><td>SoftReset[15:0]</td><td>只有將789AH寫入該寄存器時，M90E26才會重置。 </td>
    </tr>
</table>

## Software Reset 軟體重置

<table>
    <tr >
        <th colspan ="3" >Address: 00H / Type: Write / Default Value: 0000H</th>
    </tr>
    <tr>
        <td colspan="3"><img src="https://github.com/KMC1911/Atmel-M90E26/blob/main/Pictures/SoftwareReset.PNG" /></td>
    </tr>
    <tr>
        <td>Bit</td><td>Name</td><td>Description</td>
    </tr>
    <tr>
        <td>15-0</td><td>SoftReset[15:0]</td><td>只有將789AH寫入該寄存器時，M90E26才會重置。 </td>
    </tr>
</table>
程式碼
---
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

void spi*meter_read_energy()
{
int speed = 1 * 1000 \_ 1000;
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

```
