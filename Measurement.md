## L Line Current rms

<table>
    <tr >
        <th colspan ="3" >Address: 30H / Type: Read or Write / Default Value: 6886H</th>
    </tr>
    <tr>
        <td colspan="3"><img src="https://github.com/KMC1911/Atmel-M90E26/blob/main/Pictures/AdjStart.PNG" /></td>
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

## Voltage rms

<table>
    <tr >
        <th colspan ="3" >Address: 30H / Type: Read or Write / Default Value: 6886H</th>
    </tr>
    <tr>
        <td colspan="3"><img src="https://github.com/KMC1911/Atmel-M90E26/blob/main/Pictures/AdjStart.PNG" /></td>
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
