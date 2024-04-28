# Reset

M90E26 具有內建帶有滯後特性的芯片供電監控電路。 M90E26 只能在電壓範圍內運作。M90E26 有三種重置方式：上電重置、硬體重置和軟體重置。所有寄存器在重置後都會恢復到它們的默認值。

- 上電重置：上電重置在上電時啟動。
- 硬體重置：當重置引腳拉低時，硬體重置就會啟動。重置信號的寬度應超過 200μs。
- 軟體重置：當‘789AH’被寫入軟體重置寄存器（SoftReset，00H）時，軟體重置就會啟動。

## Power-on Reset 上電重置

上電重置時序圖
![m90e26-block-diragram](https://github.com/KMC1911/Atmel-M90E26/blob/main/Pictures/poweron-reset-1.PNG)
上電重置規格
![m90e26-block-diragram](https://github.com/KMC1911/Atmel-M90E26/blob/main/Pictures/poweron-reset-2.PNG)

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

## 程式碼

```
void spi_meter_reset()
{
    int speed = 1 * 1000 * 1000;
    int len = 3;
    char route[] = "/dev/spidev0.0";

    uint8_t *ret;
    uint8_t reset[len] = {0x00, 0x78, 0x9A};
    spi_recive(route, speed, reset, len, 0);
}
```
