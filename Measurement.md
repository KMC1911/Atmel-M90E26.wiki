## L Line Current rms

<table>
    <tr >
        <th colspan ="3" >Address: 48H / Type: Read / Default Value: 0000H</th>
    </tr>
    <tr>
        <td colspan="3"><img src="https://github.com/KMC1911/Atmel-M90E26/blob/main/Pictures/Irms.PNG" /></td>
    </tr>
    <tr>
        <td>Bit</td><td>Name</td><td>Description</td>
    </tr>
    <tr>
        <td>15-0</td><td>Irms[15:0]</td><td>L線電流有效值。數據格式為XX.XXX，對應於0〜65.535A。當電流超過65.535A時，建議在應用中由MCU進行處理。例如，可以在校準期間將寄存器值校準為實際值的一半，然後在應用中乘以2。</td>
    </tr>
</table>
<h3>如何在代碼中讀取電流?</h3>
<p>首先我們可以看到暫存器位置(48H)，我們將48由十六進制轉成二進制，可以得到1001000，接著根據文件要求讀取的第一位為1，因此會變成11001000接著再將其轉換回十六進制，我們會得到 0xC8。</p>  

*  十六進制 &rarr; 二進制    
48 &rarr; 1001000  
*  將讀取位加入第一位 11001000
*  二進制 &rarr; 十六進制  
11001000 &rarr; C8  

## Voltage rms

<table>
    <tr >
        <th colspan ="3" >Address: 49H / Type: Read / Default Value: 0000H</th>
    </tr>
    <tr>
        <td colspan="3"><img src="https://github.com/KMC1911/Atmel-M90E26/blob/main/Pictures/Urms.PNG" /></td>
    </tr>
    <tr>
        <td>Bit</td><td>Name</td><td>Description</td>
    </tr>
    <tr>
        <td>15-0</td><td>AdjStart[15:0]</td><td>電壓有效值。
數據格式為XXX.XX，對應於0 ~ 655.35伏特。<td>
    </tr>
</table>
<h3>如何在代碼中讀取電壓?</h3>
<p>首先我們可以看到暫存器位置(49H)，我們將49由十六進制轉成二進制，可以得到1001001，接著根據文件要求讀取的第一位為1，因此會變成11001001接著再將其轉換回十六進制，我們會得到 0xC9。</p>

