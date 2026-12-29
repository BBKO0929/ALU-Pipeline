# 自主研究與學習、Debug日誌
- **[點我回「README.md」](./README.md)**
- **[點我到「learning_log_2.md」](./learning_log_2.md)**


<a id="toc"></a>

## 目錄（點日期跳轉）

| 日期 | 內容摘要 |
|---|---|
| [7/3](#m07d03) | 影片：TT 小教室第 1~5 課。 |
| [7/4](#m07d04) | 影片：TT 小教室第 6~7 課。 |
| [7/5](#m07d05) | 影片：TT 小教室第 8~11 課。 |
| [7/6](#m07d06) | 刷題：完成 HDLBits 的 "carry-slect Adder" 到 "a priority encoder for 8-bit inputs"。 |
| [7/7](#m07d07) | 影片：清大OCW王俊堯教授數位邏輯設計第 8B~8E 講。 |
| [7/8](#m07d08) | 資料：複習7/3 - 7/7進度。 |
| [7/9](#m07d09) | 影片：看財經村長-數位IC設計面試1。 |
| [7/10](#m07d10) | 資料：複習7/3 - 7/9內容。 |
| [7/11](#m07d11) | 資料：複習7/3 - 7/10內容。 |
| [7/13](#m07d13) | 資料：複習7/3 - 7/11內容。 |
| [7/14](#m07d14) | 刷題：完成 HDLBits 的 D latch 到 Implement a JK flip-flop with only a D-type flip-flop and gates（Exams/ece241 2013 q7）。 |
| [7/15](#m07d15) | 資料：複習7/3 - 7/14內容。 |
| [7/16](#m07d16) | 影片：TT 小教室 Verilog RTL design 進階教學【Coding Style】- 【Synchronizer】 |
| [7/17](#m07d17) | 影片：TT 小教室 Verilog RTL design 進階教學【Memory】 |
| [7/21](#m07d21) | 資料：複習7/3 - 7/17內容。 |
| [7/23](#m07d23) | 資料：利用網路資源學習Vivado - How to use vivado for Beginners by Anand Raj |
| [7/24](#m07d24) | 影片：財經村長 - 如何面試上一線數位IC公司 II |
| [7/25](#m07d25) | 影片：第1講 Vivado設計流程及使用模式；How to use Vivado® Design Suite Part-5 Timing Summary Report |
| [7/27](#m07d27) | 資料：Barrel Shifters in Verilog: A Beginner’s Guide to Fast Multi-Bit Shifting |
| [7/28](#m07d28) | 資料：ALU design in Verilog using MIPS Instruction Set |
| [7/30](#m07d30) | 刷題：複習 HDLBits 7/3 - 7/17 進度。 |
| [7/31](#m07d31) | 資料：MIT 6.111 課程講義 Lecture 9《Pipelining & Verilog》(PDF) |
| [8/1](#m08d01) | ALU 設計：32bit_ALU_V1（Baseline） - 改寫 32-bit ALU baseline 版本 testbench |
| [8/2](#m08d02) | ALU 設計：32bit_ALU_V1（Baseline） - 第一次 Synthesis + Implementation 結果，並記錄收斂到 WNS 接近 0 的結果 |
| [8/3](#m08d03) | ALU_V2（pipeline）設計：完成 RTL，共歷經 5 輪修正才達到邏輯正確 |
| [8/4](#m08d04) | ALU_V2（pipeline）設計：完成 Testbench - alu_v2_tt，驗證 pipeline 版本功能 |
| [8/5](#m08d05) | ALU 設計：32bit_ALU_V2（pipeline） - 第一次 Synthesis + Implementation 結果，並記錄收斂到 WNS 接近 0 的結果 |
| [8/10](#m08d10) | Digital Design and Computer Architecture (ARM / RISC-V Edition) |
| [8/11](#m08d11) | ALU 設計優化：主動重構，把邏輯運算與 SLT 先獨立拆成一個組合邏輯，Stage1 暫存器改成**每拍無條件更新** |
| [8/12](#m08d12) | 刷題：複習 HDLBits 7/3 - 8/11 進度；完成 HDLBits 的 Shift Registers |
| [8/13](#m08d13) | 影片：Digital Design and Computer Architecture(Spring 2025) L1 - L2 |
| [8/14](#m08d14) | 影片：Digital Design and Computer Architecture(Spring 2025) L3 |
| [8/18](#m08d18) | 影片：Digital Design and Computer Architecture(Spring 2025) L4 |
| [8/19](#m08d19) | 影片：Digital Design and Computer Architecture(Spring 2025) L5 |
| [8/20](#m08d20) | 影片：Digital Design and Computer Architecture(Spring 2025) L6 |
| [8/21](#m08d21) | 刷題：複習 HDLBits 7/3 - 8/20 進度；資料：複習7/3 - 8/20 內容 |
| [9/1](#m09d01) | 刷題：複習 HDLBits 7/3 - 8/21 進度；資料：複習7/3 - 8/21 內容 |
| [9/3](#m09d03) | 影片：Digital Design and Computer Architecture(Spring 2025) L7 |
| [9/14](#m09d14) | 資料：複習7/3 - 9/3 內容 |
| [9/15](#m09d15) | 影片：Digital Design and Computer Architecture(Spring 2025) L8 |
| [9/16](#m09d16) | 影片：Digital Design and Computer Architecture(Spring 2025) L9 |
| [9/19](#m09d19) | 影片：Digital Design and Computer Architecture(Spring 2025) L10 |
| [9/21](#m09d21) | 影片：Digital Design and Computer Architecture(Spring 2025) L11 |
| [9/22](#m09d22) | 影片：Digital Design and Computer Architecture(Spring 2025) L12 |
| [9/23](#m09d23) | 影片：Digital Design and Computer Architecture(Spring 2025) L13 |
| [9/30](#m09d30) | 資料：複習7/3 - 9/23 內容 |
| [10/4](#m10d04) | 刷題：複習 HDLBits 7/3 - 9/30 進度|
| [10/5](#m10d05) | 影片：Digital Design and Computer Architecture(Spring 2025) L14 |
| [10/6](#m10d06) | 影片：Digital Design and Computer Architecture(Spring 2025) L15 |
| [10/7](#m10d07) | 影片：Digital Design and Computer Architecture(Spring 2025) L16 |
| [10/14](#m10d14) | 資料：複習7/3 - 10/7 內容 |
| [10/19](#m10d19) | 資料：複習7/3 - 10/14 內容 |
| [10/20](#m10d20) | 刷題：複習 HDLBits 7/3 - 10/19 進度|
| [10/27](#m10d27) | 資料：複習7/3 - 10/20 內容 |
| [11/17](#m11d17) | 影片：Digital Design and Computer Architecture(Spring 2025) L17 |
| [11/25](#m11d25) | 影片：Digital Design and Computer Architecture(Spring 2025) L18 |
| [12/28](#m12d28) | 影片：Digital Design and Computer Architecture(Spring 2025) L19 |
| [12/29](#m12d29) | 影片：Digital Design and Computer Architecture(Spring 2025) L20 |


---

<a id="m07d03"></a>

## 2026 年 7 月 3 日

## 今日進度：
### 影片：[TT 小教室第 1~5 課](https://www.youtube.com/watch?v=W1DlwK63fxw&list=PLuhWBQnV46Q-3oMz33PFSqjhJOvDDVUbJ)
### 刷題：完成 HDLBits 的 "basics" 到 "8-bit wide shift register of length 3(Three module)"。

## 遇到的困難與解決方案：
### 問題：在寫always、case語法撰寫不完整，導致編譯錯誤。
### 解法：於程式後面加上end、endcase，成功編譯。
```verilog
always @(*) begin
    case()

    endcase
end
```

## 關鍵知識/詞彙：
### 數位電路組成
* logic gate、memory、flip-flop、wire、bus、IO

### 晶圓廠能製作（Tape out）的layoyt檔
* GDS

### RTL（Register-Transfer Level）較 Gate-level-netlist比較
* RTL（Register-Transfer Level）較 Gate-level-netlist 高階

### wire連線
* （搭配 assign 語法）-> combinational logic

### reg（register）
* 暫存器（搭配 always 語法但不一定合成Flip-Flop）

### 硬體思維
* 同時持續處理（平行處理），程式碼先後順序不影響結果
  
### Multi-driven（重複驅動）
* 一條線被2個以上訊號驅動
  
### assign語法（持續賦值，不論順序）
* 用單等號＂＝＂（左邊需是 wire 形式，右邊可 wire 可 reg）。如果左位寬小於右邊，缺少的高位數會消失。
  
### always語法（條件賦值，有優先權問題）：
* always@(posedge clk)begin -> 循序邏輯（sequential logic），賦值用＂＜＝＂（non-blocking）
* always@(*)begin -> 組合邏輯（combinational logic），賦值用＂＝＂(blocking)，可創造出循序/組合邏輯。
* always裡面的變數須是reg形式。先給初始值 or 條件寫滿避免"Latch"
  
### 正反器（Flip-Flop）
* 又稱暫存器，同步數位電路最重要組成元件。與clock同步（上沿 0->1 positive edge, 下沿 1->0 negative edge）。邏輯深度決定電路速度
* 分清楚reset訊號跟clock是同步/非同步
* 同步reset（reset隨clock動作）：例`always@(posedge clk)begin`
* 非同步reset（reset一來就動作）：例`always@(posedge clk or negedge rst_n)begin`//低電位非同步reset
  
### 震盪器（Oscillator）
* `always #<一半的週期時間> clk=~clk`（通常用在Testbench產生clk，一般數位電路不會這樣寫）

[回目錄](#toc)

---

<a id="m07d04"></a>

## 2026 年 7 月 4 日

## 今日進度：
### 影片：[TT 小教室第 6~7 課](https://www.youtube.com/watch?v=W1DlwK63fxw&list=PLuhWBQnV46Q-3oMz33PFSqjhJOvDDVUbJ)
### 刷題：複習 HDLBits 的 "basics" 到 "8-bit wide shift register of length 3(Three module)"。

## 遇到的困難與解決方案：
### 問題：在Connecting Signals to Module Ports的時候，搞錯"by position"與"by name"這兩種方法，by position與宣告順序有關。
### 解法：複習兩種觀念，並搞懂兩者順序關聯，by position與順序有關，by name與順序無關。
```verilog
 //mod_a要求：module mod_a ( output, output, input, input, input, input );
 module top_module ( 
    input a, 
    input b, 
    input c,
    input d,
    output out1,
    output out2
);
    
    mod_a(out1, out2, a, b, c, d); //不可寫成mod_a(a, b, c, d, out1, out2);

endmodule
```

## 關鍵知識/詞彙：
### 位元運算元：
  
 | 符號 | 名稱 |
 | --- | --- |
 | ～ | Bitwise NOT |
 | ＆ | Bitwise AND |
 | ｜ | Bitwise OR |
 | ︿ | Bitwise XOR |

**每個位元獨立計算，IO位寬相同**

### 邏輯運算元：
  
 | 符號 | 名稱 |
 | --- | --- |
 | ！ | Logic NOT |
 | ＆＆ | Logic AND |
 | ｜｜ | Logic OR |

**判斷 T/F，output 為 1bit**

### Reduction運算元：
  
 | 符號 | 名稱 |
 | --- | --- |
 | ＆ | Reduction AND |
 | ｜ | Reduction OR |
 | ︿ | Reduction XOR |

**將運算元右邊陣列中的每一位元做運算，output 為 1bit**
* EX. a = 4'b0110, &a = 0 & 1 & 1 & 0 = 1'b0
  
### 關係運算元：
  
 | 符號 | 名稱 |
 | --- | --- |
 | ＝＝ | 邏輯等於 |
 | ！＝ | 邏輯不等於 |
 | ＝＝＝ | 4態等於 |
 | ！＝＝ | 4態不等於 |

**比較結果皆為1bit，＝＝＝包含 Uknown X 和 Hign Z的比較（當文字比較），＝＝遇到X or Z結果都是 X**

### 條件運算元（？：）：
**選擇條件 ? 條件成立結果 : 條件不成立結果**
    
### signed (有正負號數) vs unsigned (無正負號數)
* 宣告 wire 或 reg 時，預設為**unsigned**值
* 如果變數需要正負號，要加上**signed**保留字
* 這樣該變數的最高位(**MSB**)就是正負號**Signed bit**， 0 代表正數， 1 代表負數
* **signed**變數需要補位時，會用**signed bit**補 (**signed extension**)
* 例如：
  * `wire signed [7:0] a;`
  * `wire signed [3:0] b;`
  * `a[7]`和`b[3]`就分別是`a`和`b`的正負號
  * `assign a = 8'b1000_0011; -> a= -125 (2's complementary)`
  * `assign b = 4'b0010; -> b= +2`

### 數學運算元

| 符號 | 名稱 | 說明 | 範例 |
| --- | --- | --- | --- |
| ＋ | 加法 | 兩數相加 | assign z0 = a + b; |
| － | 減法 | 兩數相減 | assign z1 = a - b; |
| ＊ | 乘法 | 兩數相乘 | assign z2 = a * b; |
| ／ | 除法 | 兩數相除 | assign z3 = a / b; |
| ＊＊ | 指數 | 底數的次方 | assign z4 = a ** b; |
| ％ | 餘數 | 算餘數 | assign z5 = a % b; |

**注意位寬會不會Overflow（溢位）**
**注意是有正負號數 (**signed**) 還是無正負號數 (**unsigned**) 的運算**


### 位移運算元

| 符號 | 名稱 | 說明 | 範例 |
| --- | --- | --- | --- |
| >> | 邏輯右移 | 將變數右移某一固定位數，Signed bit不補位 | assign z1 = a >> 3; |
| << | 邏輯左移 | 將變數左移某一固定位數，LSB位補0 | assign z2 = a << 3; |
| >>> | 數學右移 | 將變數右移某一固定位數，Signed bit會補位 | assign z3 = a >>> 3; |
| <<< | 數學左移 | 將變數左移某一固定位數，LSB位補0 | assign z4 = a <<< 3; |

**注意位移的數量必須是 **常數** 才能合成出正確的結果**
**注意位移後的 **位寬** ，尤其是左移時，不夠時會丟失位元**
**注意是 **signed** 或是 **unsigned** 的型態，>> 和 >>> 結果不同**

### 位移運算元應用

**把一個8 bits整數除以8後四捨五入**
* wire [7:0] a;
* wire [5:0] z1;
* assign z1 = (a >> 3) + a[2]; //a[2]是位移之前的bit

**把一個8 bits整數除以8後無條件進位**
* wire [7:0] a;
* wire [5:0] z2;
* assign z2 = (a >> 3) + |a[2:0]; // |a[2:0] 是位移之前的 a[2] | a[1] | a[0]
  
**把一個8 bits整數除以8後無條件捨去**
* wire [7:0] a;
* wire [4:0] z3;
* assign z3 = (a >> 3);

[回目錄](#toc)

---

<a id="m07d05"></a>

## 2026 年 7 月 5 日

## 今日進度：
### 影片：[TT 小教室第 8~11 ](https://www.youtube.com/watch?v=W1DlwK63fxw&list=PLuhWBQnV46Q-3oMz33PFSqjhJOvDDVUbJ)
### 刷題：完成 HDLBits 的 "Adder1" 到 "Adder2"。

## 遇到的困難與解決方案：
### 問題1：
* Adder1（用兩個16位元加法器模塊合成出一個32位元加法器）
* 應題目需求：32位的加法器不需要處理進位（假設為 0）或出位（忽略)
<img width="528" height="342" alt="image" src="https://github.com/user-attachments/assets/ef7a65b8-8aba-43e0-82f1-93c8f5cb9194" />

* **ins1進位端無空接或用1位元的wire對接導致編譯錯誤**
* 原程式碼：
  ```verilog
  module top_module(
    input [31:0] a,
    input [31:0] b,
    output [31:0] sum
    );

    wire k; //處理inst0進位
    add16 inst0(a[15:0], b[15:0], 1'b0, sum[15:0], k);
    add16 inst1(a[31:16], b[31:16], k, sum[31:16], sum); 
    endmodule
    ```
  
### 解法：
* **宣告一wire"count_useless"用來接最後丟棄的進位**
  ```verilog
  module top_module(
    input [31:0] a,
    input [31:0] b,
    output [31:0] sum
    );
    //module add16 ( input[15:0] a, input[15:0] b, input cin, output[15:0] sum, output cout );
    wire k, cout_useless;// count_useless用來接最後丟棄的進位
    add16 inst0(a[15:0], b[15:0], 1'b0, sum[15:0], k);
    add16 inst1(a[31:16], b[31:16], k, sum[31:16], cout_useless);

    endmodule
  ```
* **更好的寫法（Named Connection）**
  ```verilog
  module top_module(
    input [31:0] a,
    input [31:0] b,
    output [31:0] sum
    );
    wire k;

    // 低 16 位加法
    add16 inst0(
        .a(a[15:0]),
        .b(b[15:0]),
        .cin(1'b0),
        .sum(sum[15:0]),
        .cout(k)
    );
    
    // 高 16 位加法
    add16 inst1(
        .a(a[31:16]),
        .b(b[31:16]),
        .cin(k),
        .sum(sum[31:16]),
        .cout() // 最高位進位如果不要，在具名寫法中直接留空即可
    );

    endmodule
  ```
  ### 問題2：
  * Adder2（Module fadd）
  * 不知為何需特別把module add1寫出來
  <img width="658" height="636" alt="image" src="https://github.com/user-attachments/assets/e6433c6c-69ac-486e-a1fa-9090a46052d1" />
  
  * 程式碼：
  ```verilog
  module top_module (
    input [31:0] a,
    input [31:0] b,
    output [31:0] sum
    );//
    
    wire k;
    wire cout_unused; // 用來接最後丟棄的進位

    // inst0 算出低 16 位，結果直接寫入 sum[15:0]
    add16 inst0(a[15:0], b[15:0], 1'b0, sum[15:0], k);
    
    // inst1 算出高 16 位，結果直接寫入 sum[31:16]
    add16 inst1(a[31:16], b[31:16], k, sum[31:16], cout_unused);

    endmodule

    module add1 ( input a, input b, input cin,   output sum, output cout );

    assign sum = (a ^ b) ^ cin;
    assign cout = a & b | a & cin | b & cin;// Full adder module here

    endmodule
  ```
  ### 解法：
  * **為補全最底層電路，將最底層寫的assign sum = a ^ b ^ cin;，透過中層的add16串 16次，最後再被top_module串了2次，最終在晶片上展開成一個巨大的 32 位元實體計算電路**
  * 題目用意在於：**模擬「底層 IP 不完整」的真實開發現狀、訓練「多層階層設計（Multi-level Hierarchy）」的思維**

## 關鍵知識/詞彙：
### if-else
* 由if開始，當判斷式成立時執行它的邏輯式，如果該判斷式不成立，則繼續看下一個else if的判斷式，直到某一個判斷式成立或是到達最後一個else。
* 有優先順序，按順序判斷，寫太深會影響電路速度
* 只能寫在always block裡，不論循序邏輯或是組合邏輯都可以（組合邏輯：blocking ；　循序邏輯：non-blocking）
* 組合邏輯裡的if-else要寫滿或是充當有預設值，不然會合出Latch

### clock gating
<img width="520" height="258" alt="image" src="https://github.com/user-attachments/assets/bae8818a-7af7-491f-b103-b26f397f130d" />

* Flip-Flop的clock觸發才會耗電，為節省電路功耗（省電），如果連續幾個cycle沒動作就把clock關掉，無觸發所以Q值不變
```verilog
always @(posedge clk) begin
    if (~rst_n) //reset為0（低態）觸發
        a <= 1'b0;
    else if (b)
        a <= 1'b1;
    else // 可以不寫最後這2行
        a <= a;
end
```

### case
* 只能寫在always block裡（循序、組合邏輯皆可）
* 當多選擇成立，則執行第一個成立的logic
* case、casez較常用，casez可用"?"、"z"表don't care
* 最後加default避免Latch，除非條件都寫滿
```verilog
case(狀態選擇)
    選擇1 : 邏輯式1:
    選擇2 : 邏輯式2:
    .
    .
    選擇n : 邏輯式n:
    default : 邏輯式x
endcase    
```

### for
* 只能寫在always block裡
* 迴圈條件須是固定值
* 每迴圈控制變量一定要能結束迴圈
* 常搭配array使用
```verilog
for (初始控制變量賦值; 迴圈條件; 每迴控制變量賦值) begin
    邏輯式;
end
```
* 陷阱
```verilog
module for_loop (
    input clk,
    input rst_n,
    output reg [7:0] z
);
integer i;
always @(posedge clk) begin
    if (~rst_n)
        z <= 1'b0;
    else begin
        for (i=0; i<8; i=i+1)
            z <= z + i; //不是把z值加上從1累加到7
    end
end
endmodule
```

### 遞延訊號
* 因為常需要根據pipline把需要的訊號延遲幾個cycle
* 例如某邊data path已經把值算出來，但另一邊卻要晚幾個cycle才準備好，所以可把需要的訊號延遲幾個cycle
```verilog
module pipe (
    input clk,
    input rst_n,
    input [7:0] a,
    output reg [7:0] z[8]
);
integer i;
always @(posedge clk) begin
    if (~rst_n) begin
        for (i=0; i<8; i=i+1)
            z[i] <= 1'b0;
    end
    else begin
        z[0] <= a;
        for (i=1; i<8; i=i+1)
            z[i] <= z[i-1]; //每個元素都會拿到前一個cycle值
    end
end
endmodule
```
<img width="737" height="228" alt="image" src="https://github.com/user-attachments/assets/9d222c2a-40cc-4148-91f3-f1a0f6d6e910" />

### generate
* 把電路依據控制變量產生"generate"多次（用寫程式的方式，幫你自動大量複製硬體電路、線路或模組）
* 搭配for迴圈使用，但控制變量需用"genvar"宣告
* 可產生組合、循序邏輯、module的實例化instantiate
```verilog
genvar geni;
generate
    for (初始控制變量賦值; 迴圈條件; 每迴控制變量賦值) begin
        要generate的邏輯式或是instantiate的module
    end
endgenerate
```
* 範例（批量實例化模組 (Module Instantiation)）：用 generate for 串聯 4 個全加器做成 4-bit 加法器：
```verilog
genvar i;
generate
    for (i = 0; i < 4; i = i + 1) begin: adder_block
        // 自動複製 4 個 full_adder 模組，並把引腳與索引值 i 綁定
        full_adder fa_inst (
            .a(a[i]),
            .b(b[i]),
            .cin(carry[i]),
            .sum(sum[i]),
            .cout(carry[i+1])
        );
    end
endgenerate
```

### 函數（function）
* 用來將組合邏輯打包起來，方便重複使用
* 只能寫在module裡，且只在該module裡有效
* 可以寫在module的任意地方，但建議寫在最後面
* 只能寫組合邏輯
* 都是用 blocking（＝）
* 至少一個輸入變量（input）
* 只能有一個返回值，沒有輸出
* function可以調用其他function。
```verilog
function [bitwidth-1:0] 返回變數; // 「返回變數」即為函數名
    input 宣告;
    其他變數宣告;
    begin
        邏輯式;
    end
endfunction
```

### 函數調用
* 需賦值給一個變數
* 可賦值給wire、reg、output
* 可在assign右邊，也可在always block裡的=、<=右邊
```verilog
assign Z = 函數名(input1, input2, ...);

always @(*)
    Z = 函數名(input1, input2, ...);

always @(posedge clk)
    Z <= 函數名(input1, input2, ...);
```
* EX.信號的前後位元反轉
```verilog
module test_func (
    input [7:0] a,
    output [7:0] z
);

assign z = revert(a);

function [7:0] revert;
    input [7:0] data_in;
    integer i;
    begin
        for(i=0; i<8; i=i+1) begin
            revert[7-i] = data_in[i];
        end
    end
endfunction

endmodule
```
<img width="1028" height="68" alt="image" src="https://github.com/user-attachments/assets/274cd8dd-74c6-4a1b-a03c-b43b4b29b6ec" />

* **有時候在互傳數據時，習慣有的會先傳高位，有的先傳低位**

### define
* 通常被用來定義一些常數或是程式碼的開關
* 可以橫跨所有 modules 和 Hierarchy
* 使用時於名稱前面加一撇（註：即反單引號 `）

| 特性 |  `define` (全球巨集) | `parameter` (局部參數) |
| --- | --- | --- |
| **語法關鍵字** | 開頭帶有反單引號，如 `'define DATA_WIDTH 8` | 正常宣告，如 `parameter DATA_WIDTH = 8;` |
| **作用範圍** | **全域（Global）**。只要在編譯順序中被讀取，其後所有的 `.v` 檔案、所有 Module 都能直接使用。 | **區域（Local）**。只在宣告它的該個 `module` 內部有效。 |
| **使用方式** | 呼叫時前面一定要加一撇： |  |

* EX
```verilog
`define A_BW 8
`define B_BW 4
`define Z_BW (`B_BW+`A_BW)

module test_define_1 (
    input [`A_BW-1:0] a,
    input [`B_BW-1:0] b,
    output [`Z_BW-1:0] z
);
assign z = a + b + `Z_BW*2;
endmodule
```
<img width="538" height="64" alt="image" src="https://github.com/user-attachments/assets/91351fab-1534-4bb7-bfe7-58012261b5af" />

### parameter
* 通常被用來定義一些常數或是 FSM state 的名稱
* 只在該module內有效，但可以在Hierarchy之間傳遞
* 使用時直接用名稱即可
* parameter必須有值，可以有算式，會計算好再使用。
* 語法1
```verilog
module m_name (input/output宣告);

parameter 名稱1 = 值1;
parameter 名稱2 = 值2;

endmodule
```

* 語法2
```verilog
module m_name #(
    parameter 名稱1 = 值1,
    parameter 名稱2 = 值2
)(
    input/output宣告
);
```

* 使用一（module內）：名稱
* 使用二（傳值）：
```verilog
#(.名稱1(新值1), .名稱2(新值2))
instant_name(IO連線)
```
* EX
```verilog
module test_parameter_0#(
    parameter A_BW = 8,
    parameter B_BW = 4,
    parameter Z_BW = B_BW + A_BW
)
(
    input [A_BW-1:0] a,
    input [B_BW-1:0] b,
    output [Z_BW-1:0] z
);

assign z = a + b + Z_BW*2;

endmodule

module test_top (
    input [6:0] in1,
    input [2:0] in2,
    output [9:0] out1
);

test_paramter_0 #(.A_BW(7), .B_BW(3)) //將A、B的值改變，驗證可在Hierarchy之間傳遞
 u_test_para (.a(in1), .b(in2), .z(out1));

endmodule
```
<img width="857" height="99" alt="image" src="https://github.com/user-attachments/assets/d838dbc9-fddc-4462-bb0f-85065e9d300a" />

* **state machine建議都使用parameter來寫，可讀性較高**

### define 與 parameter 有什麼不同？
| 特性 | define (全球巨集) | parameter (局部參數) |
| --- | --- | --- |
| **語法關鍵字** | 開頭帶有反單引號，如 define DATA_WIDTH 8 | 正常宣告，如 parameter DATA_WIDTH = 8; |
| **作用範圍** | **全域（Global）**。只要在編譯順序中被讀取，其後所有的 .v 檔案、所有 Module 都能直接使用。 | **區域（Local）**。只在宣告它的該個 module 內部有效。 |
| **使用方式** | 呼叫時前面一定要加一撇 | |

[回目錄](#toc)

---

<a id="m07d06"></a>

## 2026 年 7 月 6 日

## 今日進度：
### 刷題：完成 HDLBits 的 "carry-slect Adder" 到 "a priority encoder for 8-bit inputs"。

## 遇到的困難與解決方案：
### 問題：
* carry-slect Adder（選擇式加法器）
* **使用的位元範圍q0[31:16]、q1[31:16]超出了它原本宣告的[15:0]範圍，位元寬度（或範圍）越界錯誤導致編譯錯誤。**
<img width="551" height="376" alt="image" src="https://github.com/user-attachments/assets/0530f38b-d2fe-4996-aa6c-43adb3870768" />

* 原程式碼：
  ```verilog
  module top_module(
    input [31:0] a,
    input [31:0] b,
    output [31:0] sum
    );
    //module add16 ( input[15:0] a, input[15:0] b, input cin, output[15:0] sum, output cout );
    
    wire k;
    wire [15:0] q0,q1;
    add16 inst0(
        .a(a[15:0]),
        .b(b[15:0]),
        .cin(1'b0),
        .cout(k),
        .sum(sum[15:0])
    );
    
    add16 inst1(
        .a(a[31:16]),
        .b(b[31:16]),
        .cin(1'b0),
        .cout(),
        .sum(q0[31:16]) //位元寬度（或範圍）越界錯誤
    );
    
    add16 inst2(
        .a(a[31:16]),
        .b(b[31:16]),
        .cin(1'b1),
        .cout(),
        .sum(q1[31:16]) //位元寬度（或範圍）越界錯誤
    );
    
    always@(*)begin
        case(k)
            1'b0 : sum[31:16] = q0;
            1'b1 : sum[31:16] = q1;
        endcase
    end

    endmodule
    ```
  
### 解法：
* **修正q0、q1在inst1、inst2中的位元寬度**
  ```verilog
      add16 inst1(
        .a(a[31:16]),
        .b(b[31:16]),
        .cin(1'b0),
        .cout(),
        .sum(q0[15:0]) //[31:16]修正為[15:0]，雖同為 16 bits，但宣告範圍僅在 [15:0]
    );
    
    add16 inst2(
        .a(a[31:16]),
        .b(b[31:16]),
        .cin(1'b1),
        .cout(),
        .sum(q1[15:0]) //[31:16]修正為[15:0]，雖同為 16 bits，但宣告範圍僅在 [15:0]
    );
  ```
## 關鍵知識/詞彙：
### 優先編碼器
* 一種組合邏輯電路。當輸入一個多位元的向量（Vector）時，如果有多個位元同時為1，它會根據內定的優先權（通常是「最高位元優先」或「最低位元優先」），只輸出那第一個出現的1的二進位位置。
* 程式碼範例（4-bit priority encoder）：
<img width="943" height="105" alt="image" src="https://github.com/user-attachments/assets/00830233-3492-4dec-89df-450df98e20ef" />

  ```verilog
    module top_module (
    input [3:0] in,
    output reg [1:0] pos  );
    
    always @(*) begin
        if(in[0]) //當最低有效為為1，則輸出位置在q0,ex0001
            pos = 0;
        else if(in[1]) //ex.0010、0011（q0：don't care，有效位數較低）
            pos = 1;
        else if(in[2])
            pos = 2;
        else if(in[3])
            pos = 3;
        else
            pos = 0;
    end

    endmodule
  ```
  * 程式碼範例（a priority encoder for 8-bit inputs）：
    ```verilog
    // synthesis verilog_input_version verilog_2001
    module top_module (
    input [7:0] in,
    output reg [2:0] pos );
    
    always@(*)begin
        casez(in[7:0])
          8'bzzzzzzz1 : pos = 0;
          8'bzzzzzz1z : pos = 1;
          8'bzzzzz1zz : pos = 2;
          8'bzzzz1zzz : pos = 3;
          8'bzzz1zzzz : pos = 4;
          8'bzz1zzzzz : pos = 5;
          8'bz1zzzzzz : pos = 6;
          8'b1zzzzzzz : pos = 7;
          default : pos = 0;
        endcase
    end

    endmodule
    ```

[回目錄](#toc)

---

<a id="m07d07"></a>

## 2026 年 7 月 7 日

## 今日進度：
### 影片：[清大OCW王俊堯教授數位邏輯設計第 8B~8E ](https://www.youtube.com/watch?v=fW6xAPTOMm0&list=PLS0SUwlYe8czJbz5-sRtbuTleObQE9mOa)
### 資料：複習7/3 - 7/6進度。
### 刷題：複習7/3 - 7/6進度、完成 HDLBits 的 "Always nolatches" 到 "Create a 100-bit binary ripple-carry adder"。

## 遇到的困難與解決方案：
### 問題：
* Create a 100-bit binary ripple-carry adder
* **將module寫在module中、迴圈內呼叫的模組名稱寫錯導致編譯錯誤**
* 原程式碼
  ```verilog
  module top_module( 
    input [99:0] a, b,
    input cin,
    output [99:0] cout,
    output [99:0] sum 
    );
    
    add1 inst0(
        .a(a[0]),
        .b(b[0]),
        .cin(cin),
        .sum(sum[0]),
        .cout(cout[0])
    );
    
    genvar i;
	generate
        for (i=1 ; i<100 ; i++) begin : full_adder100
            add100 addi(　//呼叫名稱錯誤
                .a(a[i]),
                .b(b[i]),
                .cin(cout[i-1]),
                .sum(sum[i]),
                .cout(cout[i])
            );
    	end
	endgenerate

    module add1( //module需是獨立的
        input a, b,
        input cin,
        output cout,
        output sum
    );
        assign sum = a ^ b ^ cin;
    	assign cout = a & b | b & cin | a & cin;
        
     endmodule
    
    endmodule
  ```
  
### 解法：
* **每個模組都必須是獨立的個體**，把module add1的整段程式碼，移到top_module的endmodule外
* 把迴圈內部的 add100 改成 add1（最下面定義的基礎 1-bit 全加器名字叫做 add1）
* 修正後程式碼
```verilog
module top_module( 
    input [99:0] a, b,
    input cin,
    output [99:0] cout,
    output [99:0] sum 
);
    
    add1 inst0( // 第 0 級全加器：手動連接初始的 cin
        .a(a[0]),
        .b(b[0]),
        .cin(cin),
        .sum(sum[0]),
        .cout(cout[0])
    );
    
    genvar i;
	generate
        for (i=1 ; i<100 ; i++) begin : full_adder100 // 第 1 到 99 級全加器：利用 generate 迴圈自動串聯
            add1 addi(
                .a(a[i]),
                .b(b[i]),
                .cin(cout[i-1]),
                .sum(sum[i]),
                .cout(cout[i])
            );
    	end
	endgenerate

endmodule

module add1(
        input a, b,
        input cin,
        output cout,
        output sum
    );
        assign sum = a ^ b ^ cin;
    	assign cout = a & b | b & cin | a & cin;
        
 endmodule
```
## 關鍵知識/詞彙：
### Active Low
* 數位電路與晶片設計中，設計師確實非常偏愛使用**低態觸發 / 低電平有效（Active Low）**，由**硬體製程、電路特性以及抗干擾能力**等底層因素共同決定。
* 整理：

| 觸發方式 | 晶片負擔 | 抗干擾度 | 斷線安全（保護類訊號） | 多元件共享線路 |
| --- | --- | --- | --- | --- |
| **低態觸發（Active Low）** | **輕**（灌電流能力強） | **高**（對地低阻抗） | **高**（電壓崩潰時自動觸發保護） | **極易**（直接線與連結） |
| **高態觸發（Active High）** | **重**（拉電流能力弱） | **較低** | 較低 | 困難（需額外加邏輯閘） |

### Hazard
* 因為**硬體元件的物理延遲或設計缺陷**，導致電路在某個瞬間產生錯誤輸出（毛邊），或是讓處理器讀取到錯誤資料
  
* 分類
    * Static Hazard：輸入改變後，原本預期要維持穩定的輸出，卻在中間短暫跳變。
        * Static 1-Hazard：預期維持 1，中間卻掉了下去（1 → 0 → 1）。
        * Static 0-Hazard：預期維持 0，中間卻彈了上來（0 → 1 → 0）。
    * Dynamic Hazard：預期要從 0 變 1（或 1 變 0），但因為多條路徑延遲，輸出沒有一次到位，而是跳動了多次（0 → 1 → 0 → 1）。
      
* 防範方式
    * 加入冗餘項 (Redundant Terms / Hazard Cover)：利用卡諾圖（Karnaugh Map）圈選相鄰群組時，在兩個群組的交界處額外多圈一個「冗餘乘積項」（卡諾圖上的圈圈重疊）。多出來的邏輯閘能確保當輸入訊號在兩組之間切換時，輸出不會因為延遲而掉下去。
    * 改用同步時序電路 (Design Synchronous Logic)：現代 IC 設計最核心的解法。不要直接使用組合邏輯的輸出作為下一個電路的觸發訊號。在組合邏輯後面接一個正反器（Flip-Flop），並由全域時脈（Clock）控制。因為**毛邊只會發生在時脈週期的中間**，只要我們確保在時脈邊緣（Setup Time / Hold Time）來臨時訊號已經穩定，正反器就不會鎖存到毛邊。

[回目錄](#toc)

---

<a id="m07d08"></a>

## 2026 年 7 月 8 日

## 今日進度：
### 資料：複習7/3 - 7/7進度。
### 刷題：複習7/3 - 7/7進度、完成 HDLBits 的 "100-digit BCD ripple-carry adder（100 位的 BCD 級聯加法器）"。

## 遇到的困難與解決方案：
### 問題：
* Create a 100-digit BCD ripple-carry adder
* **Module埠宣告中，cout被定義成一個"只有 1 位元的單一導線"，沒有維度可以使用中括號 [] 去指定索引**，所以編譯錯誤
* 原程式碼
  ```verilog
	module top_module( 
    input [399:0] a, b,
    input cin,
    output cout,
    output [399:0] sum );
      
    bcd_fadd inst0(
        .a(a[3:0]),
        .b(b[3:0]),
        .cin(cin),
        .sum(sum[3:0]),
        .cout(cout[0]) //沒辦法指定索引值
    );
    
    genvar i;
    generate
        for(i=1; i<100; i++)begin : digst100
            bcd_fadd insti(
                .a(a[(4*i)+3:(4*i)]),
                .b(b[(4*i)+3:(4*i)]),
                .cin(cout[i-1]),
                .sum(sum[(4*i)+3:(4*i)]),
                .cout(cout[i]) //沒辦法指定索引值
            );
        end
    endgenerate
       
	endmodule
  ```
* 第一次修正後程式碼（加100條內部進位線cout -> cin）
* **內部串聯的最後一個進位訊號cout_temp[99]無傳送給輸出埠cout**再次編譯錯誤
  ```verilog
    module top_module( 
    input [399:0] a, b,
    input cin,
    output cout,
    output [399:0] sum );
    
    wire [99:0]cout_temp; //加100條內部進位線cout_temp[i] -> cin[i+1]
    
    bcd_fadd inst0(
        .a(a[3:0]),
        .b(b[3:0]),
        .cin(cin),
        .sum(sum[3:0]),
        .cout(cout_temp[0])
    );
    
    genvar i;
    generate
        for(i=1; i<100; i++)begin : digst100
            bcd_fadd insti(
                .a(a[(4*i)+3:(4*i)]),
                .b(b[(4*i)+3:(4*i)]),
                .cin(cout_temp[i-1]),
                .sum(sum[(4*i)+3:(4*i)]),
                .cout(cout_temp[i])
            );
        end
    endgenerate

	endmodule
  ```  
### 解法：
* 修正後程式碼（加100條內部進位線；cout_temp[99]傳送給輸出埠cout）
```verilog
  module top_module( 
    input [399:0] a, b,
    input cin,
    output cout,
    output [399:0] sum );
    
    wire [99:0]cout_temp; //加100條內部進位線cout_temp[i] -> cin[i+1]
    
    bcd_fadd inst0(
        .a(a[3:0]),
        .b(b[3:0]),
        .cin(cin),
        .sum(sum[3:0]),
        .cout(cout_temp[0])
    );
    
    genvar i;
    generate
        for(i=1; i<100; i++)begin : digst100
            bcd_fadd insti(
                .a(a[(4*i)+3:(4*i)]),
                .b(b[(4*i)+3:(4*i)]),
                .cin(cout_temp[i-1]),
                .sum(sum[(4*i)+3:(4*i)]),
                .cout(cout_temp[i])
            );
        end
    endgenerate
    
    assign cout = cout_temp[99]; //cout_temp[99]傳送給輸出埠cout

	endmodule
```
## 關鍵知識/詞彙：
### Create a 100-digit BCD ripple-carry adder
* 更好的撰寫方式（減少編譯器的剖析樹（Parse Tree）深度、編譯時間，因為消除了硬體算術公式）
  ```verilog
  module top_module( 
    input [399:0] a, b,
    input cin,
    output cout,
    output [399:0] sum 
	);
    
    wire [99:0] cout_temp; // 100 級的內部進位線
    
    //直接平行宣告 100 個 bcd_fadd 實例
    // 語法結構：模組名 實例名 [範圍] ( 埠接線 );
    bcd_fadd inst [99:0] (
        .a(a),                // 自動將 400-bit 對應到 100 個 4-bit 輸入
        .b(b),                // 自動將 400-bit 對應到 100 個 4-bit 輸入
        .cin({cout_temp[98:0], cin}), // 關鍵：把前 99 個進位與初始 cin 串起來當作 100 個 cin
        .sum(sum),            // 自動將 400-bit 對應到 100 個 4-bit 輸出
        .cout(cout_temp)      // 100 個進位輸出直接接給 cout_temp
    );
    
    assign cout = cout_temp[99]; // 將最後一級的進位送給頂層

	endmodule
  ```
  
* bcd_fadd模組程式碼
  ```verilog
  module bcd_fadd (
    input [3:0] a,     // 4-bit BCD 數字 (0~9)
    input [3:0] b,     // 4-bit BCD 數字 (0~9)
    input cin,         
    output cout,       
    output [3:0] sum   
	);

    reg [4:0] sum_temp; //設計5-bit寬度是為了捕捉最高進位，防止4-bit溢位 (最大值：9 + 9 + 1 = 19)

    always @(*) begin
        sum_temp = a + b + cin;
        
        //判斷有沒有超過十進位的9，超過需加6
        if (sum_temp > 5'd9) begin
            sum  = sum_temp + 5'd6; // 超過9，加6
            cout = 1'b1;            // 產生 BCD 進位
        end else begin
            sum  = sum_temp[3:0];   // 沒超過 9，直接當作結果
            cout = 1'b0;            // 不進位
        end
    end

	endmodule
  ```

[回目錄](#toc)

---

<a id="m07d09"></a>

## 2026 年 7 月 9 日

## 今日進度：
### 影片：[看財經村長-數位IC設計面試 ](https://www.youtube.com/watch?v=yATdPIrKdug&t=2092s)
### 刷題：完成 HDLBits - "Combinational Logic" 中的 "Basic gates"。

## 遇到的困難與解決方案：
### 問題：
* Ringer
* **用軟體思維來寫硬體**
* 原程式碼：
  ```verilog
  module top_module (
    input ring,
    input vibrate_mode,
    output ringer,       // Make sound
    output motor         // Vibrate
	);

    assign ringer = (ring == 1'b1 && vibrate_mode == 1'b0) ? 1'b1 : 1'b0; //響鈴條件：有來電 (ring) 且 沒有開啟震動模式 (not vibrate_mode)
    assign motor = (ring == 1'b1 && vibrate_mode == 1'b1) ? 1'b1 : 1'b0; //震動條件：有來電 (ring) 且 開啟了震動模式 (vibrate_mode)
    
	endmodule
  ```
  * Gatesv(數位訊號處理與向量切片（Vector Slicing）練習)
  * 題目要求out_different檢查自己與左邊鄰居是否不同，in[3]的左邊是in[0]，但程式碼未將in[3]、in[0]做比較而導致編譯錯誤（位元寬度不匹配）
<img width="960" height="246" alt="image" src="https://github.com/user-attachments/assets/e2810095-f470-4a6b-b27d-3914b8dbbbb6" />

  * 原程式碼
  	```verilog
   	module top_module( 
    input [3:0] in,
    output [2:0] out_both,
    output [3:1] out_any,
    output [3:0] out_different );
    
    assign out_both = in[3:1] & in[2:0]; //檢查自己與左邊鄰居是否皆為 1 (3-bit 輸出)
    assign out_any = in[3:1] | in[2:0]; //檢查自己與右邊鄰居是否任一為 1 (3-bit 輸出，注意左側宣告是 [3:1])
    assign out_different = in[3:1] ^ in[2:0]; //位元寬度不匹配

	endmodule
  	```
   
### 解法：
* Ringer（更好的寫法）
* **業界**更推崇的精簡寫法：**直接使用邏輯閘**，**直接寫邏輯運算子**，腦海中可以直接浮現出電路圖。
* 修改後程式碼
```verilog
module top_module (
    input ring,
    input vibrate_mode,
    output ringer,       
    output motor         
);

    assign ringer = ring & ~vibrate_mode; //ring 獨立出現，就代表 ring == 1'b1；~vibrate_mode，就代表 vibrate_mode == 1'b0。
    assign motor = ring & vibrate_mode; 
    
endmodule
```
* Gatesv(數位訊號處理與向量切片（Vector Slicing）練習)
* out_different前三個位元 [2:0]：正常跟左邊鄰居比較（不用環繞），最高位元 [3]：單獨拉出來跟 in[0] 做環繞比較。
* 修改後程式碼
  ```verilog
  module top_module( 
    input [3:0] in,
    output [2:0] out_both,
    output [3:1] out_any,
    output [3:0] out_different );
    
    assign out_both = in[3:1] & in[2:0];
    assign out_any = in[3:1] | in[2:0];
    assign out_different[2:0] = in[3:1] ^ in[2:0];
    assign out_different[3] = in[3] ^ in[0];

	endmodule
  ```

## 關鍵知識/詞彙：
### Latch、Flip-flop根本差異
* Latch（平緣觸發）
  * 當控制信號(clk)處於有效電平時，Latch會持續追蹤輸入端的變化，並將這些變化反映到輸出端。
    
* Flip-flop（邊緣觸發）
  * 只在時鐘信號的特定邊緣(上升沿或下降沿)捕捉輸入資料，並在該瞬間更新輸出。

### Latch的電路實現與HDL描述
<img width="196" height="286" alt="image" src="https://github.com/user-attachments/assets/60c7747b-b0f1-46a7-b6f7-c8995f339fe5" />

```verilog
module d_latch (
     input   rst_n,
     input   en,
     input   d,
     output  q
);

// 1. (!rst_n) -> 低電平重設，輸出 0
// 2. (en)     -> 致能開啟，輸出 d (隨輸入變動)
// 3. : q      -> 致能關閉，維持原值 (鎖存狀態)

	assign q = (!rst_n) ? 0 : (en) ? d : q;

 endmodule
```

### Setup Time與Hold Time的定義與重要性
<img width="400" height="158" alt="image" src="https://github.com/user-attachments/assets/5220f383-c71d-47c3-b344-c70dfdb6acbb" />

* Setup Time
  * Setup time(Tsu)是指在時鐘有效邊緣(例如上升沿)到來之前，資料輸入端(D)的信號必須保持穩定不變的最短時間。確保Flip-flop內部的主Latch能夠正確地採樣並鎖存輸入資料。
  * Setup time的長短取決於Flip-flop內部電路的速度特性。
  
* Hold Time
  * Hold time(Th)是指在時鐘有效邊緣(例如上升沿)到來之後，資料輸入端(D)的信號必須繼續保持穩定不變的最短時間。確保Flip-flop能夠完全穩定地鎖存資料，新資料不會過早到達而破壞正在被捕捉的資料。
  * 通常比setup time短得多
  * Hold violation(保持時間違規)發生在資料路徑延遲太短，新資料過早到達的情況。與時鐘週期無關，通常需要透過插入延遲(如buffer)來修復。

### clock skew（時鐘偏斜的影響與計算）
<img width="231" height="239" alt="image" src="https://github.com/user-attachments/assets/15418ac1-440d-420c-8644-a10223246c89" />
<img width="337" height="313" alt="image" src="https://github.com/user-attachments/assets/ba0c8bac-59a2-4208-9c7e-76f5280483e4" />


* 同一個時脈源發出的訊號，到達晶片內不同觸發器（Flip-Flop）的時間差。
  
* 為甚麼會產生
  * 距離不同：有的觸發器離時脈輸入端（Clock Source）很近，有的拉了幾毫米遠。
  * 電阻電容（RC Delay）：金屬佈線本身有電阻和電容，線越長，訊號傳得越慢。（電容充電時間）
  * 緩衝器（Buffer）數量不同：為了推動大量硬體，時脈線上會加很多 Buffer，這也會帶來延遲。

* 對電路影響
  * 導致 Setup Time（建立時間）違規 ── 晶片跑不快
    * 如果後級的觸發器比前級「晚」收到時脈，前級提早變更資料，後級可能來不及發出正確訊號。
  * 導致 Hold Time（保持時間）違規 ── 晶片直接報廢
    * 如果後級的觸發器比前級「早」收到時脈，前級剛吐出的新資料可能會在後級還沒鎖存舊資料前，就直接衝過去把舊資料洗掉
    
* 如何解決
  * 建立「時鐘樹」（Clock Tree Synthesis, CTS）
    * 不能像接延長線那樣一條線拉到底，必須像大樹的樹枝一樣，確保從樹幹（主時脈）到每個樹葉（觸發器）的路徑 長度、Buffer 數量和負載完全對稱。
  * Clock Gating

* 設計實踐
  * 在實際專案中，時鐘樹設計通常佔用顯著的佈線資源和功耗。良好的時鐘樹設計不僅要控制skew，還要考慮功耗、面積、可測試性等多個維度。
 
### setup time violation 修復策略 1 - 增加clk週期（降頻）
* 優點：實施簡易
* 缺點：降低系統整體工作頻率、效能，設計中往往是最終選擇的方案

### setup time violation 修復策略 2 - 插入流水線暫存器(Pipelining)
<img width="453" height="265" alt="image" src="https://github.com/user-attachments/assets/627fc495-9eba-49e8-91e5-33d86bc13a93" />

* 在長的組合邏輯路徑中間插入額外的Flip-Flop，將一個長路徑分割成多個短路徑，從而減少每段的 data path delay
* 優點：可以顯著提高最大工作頻率，是高性能設計的標準做法。可以讓多個資料同時在不同階段處理，提高吞吐量
* 缺點：增加了資料的延遲週期(latency)，從輸入到輸出需要更多時鐘週期，還會增加面積和功耗，並可能使控制邏輯變得更複雜。
* 設計考量：切割點需要仔細選擇（有沒有辦法算出正確的值），要在邏輯的自然邊界處切割，避免造成組合邏輯的不平衡。

### setup time violation 修復策略 3
### Buffer插入與邏輯複製
* 當critical path上某個節點的負載(fanout)過大，導致驅動能力不足、轉換時間變慢、net delay增加時，可以採用兩種技術：
  * Buffer Insertion (插入緩衝器)：在長線路或高fanout節點插入repeater buffer，分段驅動負載，減少整體延遲。（能夠提供額外驅動能力，還能降低線路的RC延遲效應）
  * Logic Replication (邏輯複製)：複製產生高fanout信號的邏輯gate，讓每個副本驅動部分負載，從而減少單一gate的負擔。
* 權衡考量：Buffer insertion會增加面積和功耗，而logic replication則會增加更多面積(因為複製了邏輯)。

### Cell Sizing／Gate Upsizing
* 當timing report顯示cell delay佔比較大(而非net delay)，表示gate本身的驅動能力不足。解決方法是將標準單元庫中的小尺寸cell替換為大尺寸cell
* 作用機制：更大的cell具有更寬的電晶體通道，能提供更大的驅動電流，加快輸出轉換速度，降低cell delay。
* 大尺寸cell會增加面積、輸入電容(可能影響前級timing)、和功耗。（針對critical path上delay最大的幾個cell進行選擇性upsizing即可）

### 更換Vt類型(Threshold Voltage Tuning)
* LVT (Low-Vt)：速度最快(延遲最小)，但漏電流最大，靜態功耗高
* SVT (Standard-Vt)：性能與功耗的折衷選擇
* HVT (High-Vt)：速度最慢，但漏電流最小，適合非關鍵路徑
* 代價與風險：
  * 漏電功耗大幅上升，影響待機功耗和總功耗預算
  * Cell變快可能使hold time更緊張，因為最小路徑延遲減小
  * 可能加劇IR drop問題和on-chip variation，在某些corner下反而更差
  * 影響yield，因為LVT cell對製程變異更敏感。
* 最佳實踐：採用multi-Vt設計策略：critical path用LVT，非關鍵路徑用HVT，大部分用SVT。

### setup time violation 修復策略 4
### 時鐘偏斜優化(Clock Skew Scheduling)
* 刻意調整 clock skew，可以在不改變電路結構的情況下改善 timing。對於 setup violation，可以引入 positive skew，讓 capture FF 的時鐘稍微延遲到達，給予資料更多傳播時間。

### 邏輯重構(Logic Restructuring)
* 透過重新組織組合邏輯的結構來減少延遲，例邏輯分解(factoring)、critical path 的優先運算等

### 實體設計優化(Physical Design)
* 將相關的 cell 放得更近、使用較低層的金屬層以減少電阻、避開擁擠區域、使用更寬的線等

### **綜合性的優化策略**
* 一般的優化流程：
  * 先做大架構層面的改動：如增加流水線、降頻(如果可行)、重新 partition 模組等
  * 再做RTL 層級的優化：如邏輯重構、減少組合邏輯深度、優化狀態機等
  * 最後在 P&R 階段做細部調整：包括 gate sizing、buffer insertion...
  * 迭代優化：時序優化是迭代過程。修復一處 violation 可能在別處產生新的問題

### critical path
* 晶片內所有邏輯路徑中，訊號傳遞速度最慢、延遲（Delay）最長的那一條路徑

### hold time violation 修復策略 1 - 增加資料路徑延遲
* Hold violation與setup violation本質上相反；setup是資料來得太慢，hold是資料來得太快或變化得太早
* Hold violation與時鐘週期無關（頻率降到很低，hold問題依然存在）
* hold violation通常被認為比setup violation更嚴重（降頻無法修）
* **增加資料路徑延遲**可讓新資料晚一點到達capture FF

### hold time violation 修復策略 2
### 插入延遲元件
* 插入Buffer：在資料路徑上插入一個或多個 buffer，增加 propagation delay
* 插入位置：通常在 launch FF 的輸出端或組合邏輯路徑的早期階段插入（同時影響所有由該 FF 驅動的路徑）
* 插入Delay Cell：標準單元庫通常提供專用的 delay cell（如 DELAY、DELLN 等），這些 cell 專門用於增加延遲而不改變邏輯功能（相比普通 buffer、delay cell 有更可預測的延遲特性）
* 注意事項：增加面積和功耗（尤其是動態功耗）。

### 調整時鐘偏斜
* 減小 clock skew，甚至引入 negative skew（讓 capture FF 的時鐘提前到達），可以給資料更多的保持時間。
* 注意事項：調整 skew 會同時影響 setup 和 hold timing，需要做好 clock tree 的 balance。

### 插入 Lock-up Latch
* 在路徑中插入一個低電平有效的 Latch。在時鐘的高電平期間，latch 處於保持狀態，輸出不變；在低電平期間，latch 透明，資料通過。
* 注意事項：Lock-up latch 會增加 data latency（半個週期），並增加面積和功耗。

### Hold Fix的最佳實踐
* 實際設計流程中，hold violation的修復通常在P&R的後期階段進行，因為：
  * Hold timing對實際的placement和routing非常敏感,只有在physical design確定後,才能準確評估hold violations
  * 現代P&R工具通常有自動的hold fixing功能,會在post-CTS或post-route階段自動插入所需的buffer/delay cell
  * Hold fix通常是最後的收尾工作，在setup timing基本達標後才進行大規模的hold fixing。
  * 設計者需要在設定P&R constraints時,給予工具足夠的buffer insertion彈性，並在chip finishing階段仔細檢查hold fix的結果，確保沒有過度修復(over-fixing)或遺漏關鍵路徑。

[回目錄](#toc)

---

<a id="m07d10"></a>

## 2026 年 7 月 10 日

## 今日進度：
### 資料：複習7/3 - 7/9內容。
### 刷題：複習 HDLBits 的 "Modules" 到 "Basic Gates"；完成 HDLBits - Arithmetic circuits 的 half adder 到 signed addition overflow。

## 遇到的困難與解決方案：
### 問題：誤解溢位判斷。
### 解法：
### 溢位只會發生在「這兩種情況」
* 正數 ＋ 正數 ＝ 變成負數（正溢位）
* 負數 ＋ 負數 ＝ 變成正數（負溢位）

### 溢位
* 專指「有號數（Signed Number）」在進行加減法運算時，因為答案太大或太小，導致 8-bit 的空間裝不下，進而使「符號位元（Sign bit）」被錯誤篡改的硬體災難。

### 今日例題 - signed addition overflow
```verilog
module top_module (
    input [7:0] a,
    input [7:0] b,
    output [7:0] s,
    output overflow
); //

    assign s = a + b;// 兩數相加
    assign overflow = ~(a[7] ^ b[7]) & (a[7] ^ s[7]);// 判斷溢位：最高位元同為1 or 0且與最高輸出位元數字相反

endmodule
```

## 關鍵知識/詞彙：
### Variable index　變數索引（為什麼「變數索引」在硬體裡是巨大的 MUX？）
* 在寫 C++ 或 Python 時，data[index] 只是叫 CPU 去記憶體某個地址「看一眼」，記憶體很大、index 再大也沒差。
* 晶片不是軟體，晶片是「用金屬線焊死」的電路板！。如果電路是 out = data[index]，這代表硬體必須做到：「不論 index 傳進來是多少，out 都要能拿到對應的資料。」（不可以有空的資料）
* 當 data 的範圍很大時，晶片的速度（時脈頻率）會被拖垮！

### Variable part-select 變數局部選擇（變數動態切片 +: 與 -:）
* 在硬體設計中，合成器有一個死命令：「拉出來的總線（Bus），在晶片做出來時，有幾根銅線必須是確定的！」
* 假設寫 out = data[index : index+3]：
  * 冒號左右兩邊都有變數（index 和 index+3），在數學解析上會判定「這個範圍的寬度可能隨時在變」，導致編譯錯誤
* 正確寫法（焊死寬度，只動起點）
  * data[起點 +: 寬度] or data[起點 -: 寬度]
  * "+"代表從起點往高位元數 4 個；"-"代表從起點往低位元數 4 個
* 今日範例程式 256-to-1 multiplexer
  ```verilog
  module top_module( 
    input [1023:0] in,
    input [7:0] sel,
    output [3:0] out );
    
    assign out = in[sel*4 +: 4]; //選出 1024bit 資料中，某位置的 4bit 資料

	endmodule
  ```   

[回目錄](#toc)

---

<a id="m07d11"></a>

## 2026 年 7 月 11 日

## 今日進度：
### 資料：複習7/3 - 7/10內容。
### 刷題：複習 HDLBits 的 "Modules" 到 "multiplexers"；完成 HDLBits - Arithmetic circuits。

## 遇到的困難與解決方案：
### 問題：create a 4-digit BCD ripple-carry adder
* 在做賦值後出現寬度截斷警告（Truncation Warning）。
* 原程式碼：
  ```verilog
  module top_module ( 
    input [15:0] a, b,
    input cin,
    output cout,
    output [15:0] sum );
    
    wire [3:0]k;
    bcd_fadd inst0(
        .a(a[3:0]),
        .b(b[3:0]),
        .cin(cin),
        .sum(sum[3:0]),
        .cout(k[0])
    );
    
    genvar i;
    generate
        for(i=1; i<4; i++)begin : bcd_adder16
            bcd_fadd insti(
                .a(a[4*i+3 : 4*i]), //等號右邊算出來的結果是一個 32-bit 整數，但等號左邊的接收目標寬度卻只有 4-bit
                .b(b[4*i+3 : 4*i]), //等號右邊算出來的結果是一個 32-bit 整數，但等號左邊的接收目標寬度卻只有 4-bit
                .cin(k[i-1]),
                .sum(sum[4*i+3 : 4*i]),//等號右邊算出來的結果是一個 32-bit 整數，但等號左邊的接收目標寬度卻只有 4-bit
                .cout(k[i])
            );
        end
    endgenerate
    
    assign cout = k[3];

	endmodule
  ```
  
  * 編譯器強會行把高位元的 28 個 bit 全部丟棄，只留下最低的 4 個 bit。
### 解法：
### 改用變數動態切片 +: 與 -: 撰寫，明確告訴編譯器「起點是 4*i，寬度死死就是 4」
* 修改後程式碼
  ```verilog
  module top_module ( 
    input [15:0] a, b,
    input cin,
    output cout,
    output [15:0] sum );
    
    wire [3:0]k;
    bcd_fadd inst0(
        .a(a[3:0]),
        .b(b[3:0]),
        .cin(cin),
        .sum(sum[3:0]),
        .cout(k[0])
    );
    
    genvar i;
    generate
        for(i=1; i<4; i++)begin : bcd_adder16
            bcd_fadd insti(
                .a(a[4*i +: 4]), //動態切片 +: 與 -: 撰寫
                .b(b[4*i +: 4]), //動態切片 +: 與 -: 撰寫
                .cin(k[i-1]),
                .sum(sum[4*i +: 4]), //動態切片 +: 與 -: 撰寫
                .cout(k[i])
            );
        end
    endgenerate
    
    assign cout = k[3];

	endmodule
  ```

## 關鍵知識/詞彙：
### 16-bit BCD_adder
* 雖編譯成功且執行結果正確，但在硬體描述語言中踩到了「一線多接（Multiple Drivers）」的語法地雷！
* 雖然在某些極端寬容的編譯器可以過，但在很多標準的 Linter（語法檢查器）或 HDLBits 的環境中，將最後一級同時接到內部陣列又透過 assign 指定的方式，容易導致陣列邊界混淆或多重驅動判定錯誤。
* 原程式碼：
  ```verilog
  module top_module ( 
    input [15:0] a, b,
    input cin,
    output cout,
    output [15:0] sum );
    
    wire [3:0]k;
    bcd_fadd inst0(
        .a(a[3:0]),
        .b(b[3:0]),
        .cin(cin),
        .sum(sum[3:0]),
        .cout(k[0])
    );
    
    genvar i;
    generate
        for(i=1; i<4; i++)begin : bcd_adder16
            bcd_fadd insti(
                .a(a[4*i +: 4]),
                .b(b[4*i +: 4]),
                .cin(k[i-1]),
                .sum(sum[4*i +: 4]),
                .cout(k[i]) //k[3] 被千位數加法器的 .cout(k[3]) 驅動（塞資料進去）。
            );
        end
    endgenerate
    
    assign cout = k[3]; //同時又宣告了 assign cout = k[3];

	endmodule
  ```
  
* 更好的撰寫方式
  ```verilog
  module top_module ( 
    input [15:0] a, b,
    input cin,
    output cout,
    output [15:0] sum 
	);
    
    // 宣告 5 根進位線（k[0] 到 k[4]）
    wire [4:0] k;
    
    // 把頭尾焊死接到頂層介面
    assign k[0] = cin;
    assign cout = k[4];
    
    genvar i;
    generate
        for(i=0; i<4; i++) begin : bcd_adder16
            bcd_fadd insti(
                .a(a[4*i+3 : 4*i]),
                .b(b[4*i+3 : 4*i]),
                .cin(k[i]),       // i=0 時就是 cin
                .sum(sum[4*i+3 : 4*i]),
                .cout(k[i+1])     // i=3 時輸出給 k[4]，就是 cout
            );
        end
    endgenerate

	endmodule
  ```

[回目錄](#toc)

---

<a id="m07d13"></a>

## 2026 年 7 月 13 日

## 今日進度：
### 資料：複習7/3 - 7/11內容。
### 刷題：完成 HDLBits 的 Karnaugh Map to Circuit 到 DFF with byte enable。

## 遇到的困難與解決方案：
### 問題：
### using one 4-to-1 multiplexer and as many 2-to-1 multiplexers as required
<img width="388" height="361" alt="image" src="https://github.com/user-attachments/assets/511aa44c-348d-41be-bb10-6f97ac0a3164" />

* 如何優化並寫成更精簡程式碼
* 原程式碼：
  ```verilog
	module top_module (
    input c,
    input d,
    output [3:0] mux_in
	); 
    
    assign mux_in[0] = c ? 1'b1 : d ? 1'b1 : 0; //如果 c 是 1 輸出 1；否則如果 d 是 1 輸出 1；如果都不是就輸出 0。
    assign mux_in[1] = 1'b0; //直接接地（GND）
    assign mux_in[3] = (c & d) ? 1'b1 : 1'b0; //當 c 和 d 同時為 1 時輸出 1。
    assign mux_in[2] = (~d) ? 1'b1 : 1'b0; //如果 ~d 成立就輸出 1，否則輸出 0。
    
	endmodule
  ```

### DFF with byte enable
* if - else 造成了不必要的「優先權」與「資料遺失」
<img width="932" height="113" alt="image" src="https://github.com/user-attachments/assets/8b8a3b2d-b80d-4c60-beae-c8e60469a240" />

* 原程式碼：
  ```verilog
  module top_module (
    input clk,
    input resetn,
    input [1:0] byteena,
    input [15:0] d,
    output [15:0] q
	);
    
    always@(posedge clk)begin //DFF 正緣觸發
        if(~resetn)　//低態reset
            q <= 16'h0;
        else if(byteena[1])
            q[15:8] <= d[15:8]; //byteena[1] controls the upper byte
        else if(byteena[0])
            q[7:0] <= d[7:0]; //byteena[0] controls the lower byte 
        else
            q <= d;
    end

	endmodule
  ```
  
* 當 **byteena = 2'b11（兩個位元組都要寫入）時**：因為 if (byteena[1]) 成立了，硬體執行完 q[15:8] <= d[15:8] 之後，就會直接跳過後面的 else if (byteena[0])，結果導致低位元組（q[7:0]）完全沒有更新。
* 當 **byteena = 2'b00（兩個位元組都不寫入，維持原值）時**：硬體會一路走到最後的 else，執行 q <= d;。這意味著即使致能訊號是 0，輸入資料 d 還是被硬生生寫進去了，暫存器失去了「保留舊值」的功能。

### 解法：
### using one 4-to-1 multiplexer and as many 2-to-1 multiplexers as required
* 改寫in[0]、in[2]、in[3]程式碼
* 修改後程式碼
  ```verilog
	module top_module (
    input c,
    input d,
    output [3:0] mux_in
	);    
    
    assign mux_in[0] = c | d;  // OR 閘（c or d 任一為 1 就輸出 1）
    assign mux_in[1] = 1'b0;   // 接地
    assign mux_in[2] = ~d;     // NOT 閘（反相 d 輸出 1）
    assign mux_in[3] = c & d;  // AND 閘（當 c and d 為 1 就輸出 1）
    
	endmodule
  ```

### DFF with byte enable
* 在實體晶片中，高位元組（High Byte, [15:8]）和低位元組（Low Byte, [7:0]）的寫入控制是各自獨立、互不干涉的。
* 在重置之外，我們應該用兩個獨立的 if 條件句來分別控制它們，而當致能訊號為 0 時，什麼都不要寫（隱式保留原值）
* 修改後程式碼：
  ```verilog
    module top_module (
    input clk,
    input resetn,
    input [1:0] byteena,
    input [15:0] d,
    output [15:0] q 
	);
    
    
    always @(posedge clk) begin
        if (~resetn) begin
            q <= 16'h0;       
        end 
		else begin
		
            if (byteena[1]) begin
                q[15:8] <= d[15:8]; 
            end
            
            if (byteena[0]) begin
                q[7:0] <= d[7:0];   
            end
            
            // 如果 byteena[1] 或 byteena[0] 為 0，
            // 沒寫 else 代表硬體會自動維持 q 的上一個狀態（保留原值），這才是正確的暂存器行為！
        end
    end

	endmodule
  ```
* 另寫法：
  ```verilog
  always @(posedge clk) begin
    	if (~resetn) begin
        	q <= 16'h0;
    	end
  		else begin
        	q[15:8] <= byteena[1] ? d[15:8] : q[15:8]; // 1 就寫入新值，0 就維持原本的 q
        	q[7:0]  <= byteena[0] ? d[7:0]  : q[7:0];
    	end
	end
  ```
    

## 關鍵知識/詞彙：
### 再次分析位元運算子（Bitwise）」與「邏輯運算子（Logical）
* 當訊號只有 1-bit 時，0 就是假，1 就是真。這時候位元運算（~, &）跟邏輯運算（!, &&）在數學上的結果完全等價，合成器最後長出來的實體電路也是同一個邏輯閘。  
* 雖然怎麼寫都對，但通常硬體工程師在編寫組合邏輯（處理資料、訊號線）時，會優先使用位元運算子（~, &, |），因為這樣最直覺地對應到硬體邏輯閘。 
* 邏輯運算子（!, &&, ||）通常只會保留給條件判斷（例如 if (rst_n && valid) 這種用來控制狀態機或觸發條件的地方）。

### 高電位非同步reset（8 D flip-flops with active high asynchronous reset）
* 範例 - Dff8ar
  ```verilog
  module top_module (
    input clk,
    input areset,   // 高電位非同步reset
    input [7:0] d,
    output [7:0] q
	);
    //觸發條件： clk 的正邊緣，以及 areset 的正邊緣（因為是高電位有效）
    always@(posedge clk or posedge areset)begin
        if(areset)
            q <= 0;
        else
            q <= d;
    end

	endmodule
  ```
  
### 高電位同步reset
  * 範例 - Dff8r（8 D flip-flops with active high synchronous reset）
    ```verilog
    module top_module (
    input clk,
    input reset,            // 同步 reset
    input [7:0] d,
    output [7:0] q
	);
    
    always@(posedge clk)begin
        if(reset)
            q <= 0;
        else
            q <= d;
    end

	endmodule

    ```

### 使用 begin...end 的 4 大核心好處
1. 確保多個硬體動作「同生共死」
* 晶片設計中，常常要在某個條件成立時，同時改變多個訊號（例如：重置時，要把 q 清零，同時把 valid 訊號也清零）。
* 好處： 用 begin...end 包起來，這兩件事在硬體上才會同時受到同一個條件控制。

2. 徹底絕殺「隱形 Bug」
* 如果只有一行而沒加 begin...end，未來你在維護、修改程式碼時，隨手多補了一行指令，編譯器並不會報錯，但這行新指令會直接脫離控制，產生非常難抓的邏輯 Bug（通常要進模擬器看波形才會發現）。
* 好處： 從一開始就寫好 begin...end，未來要隨時增加、刪除程式碼都非常安全。

3. 程式碼架構層次分明（極速 Debug）
* 當程式碼變得非常龐大，有大量的 if-else 嵌套（Nest）時，良好縮排的 begin...end 會形成一塊一塊的「電路區域」。
* 好處： 大幅縮短 Debug 的時間。

4. 業界標準規範（專業度的體現）
* 在聯發科（MediaTek）或各大 IC 設計廠的 Coding Style Guide（程式碼規範原則） 中，為了防止上述的各種人類肉眼失誤，通常都是強迫一律加上 begin...end。

[回目錄](#toc)

---

<a id="m07d14"></a>

## 2026 年 7 月 14 日

## 今日進度：
### 刷題：完成 HDLBits 的 D latch 到 Implement a JK flip-flop with only a D-type flip-flop and gates（Exams/ece241 2013 q7）。

## 遇到的困難與解決方案：
### 問題：
### Exams/ece241 2014 q4
* z 的輸出邏輯錯誤 (Timing Bug)： z 是一個純組合邏輯，它是直接接在暫存器輸出 Q 後面的 NOR 閘。
* 將 z 一併寫在循序邏輯電路中，造成 output z 資料獲取比實際慢一個 D 正反器的時脈週期
<img width="463" height="345" alt="image" src="https://github.com/user-attachments/assets/41b0f37d-3c79-4e73-bdde-d185887ceab1" />

* 原程式碼：
  ```verilog
	module top_module (
    input clk,
    input x,
    output z
	);
    
    reg [2:0]q;
    
    always@(posedge clk)begin
        q[0] <= x ^ q[0];
        q[1] <= x & (~q[1]);
        q[2] <= x | (~q[2]);
        z <= ~(q[0] | q[1] | q[2]); //將 z 一併寫在循序邏輯電路中
    end

	endmodule
  ```
  * 硬體長相：因為把 z <= ... 寫在 always @(posedge clk) 裡面，編譯器會認定：「z 也是一個必須在時脈正邊緣更新的暫存器！」
  * 實際電路：q[0], q[1], q[2] 的訊號先拉到一個 NOR 閘。NOR 閘的輸出，會再接一個實體的 D 暫存器，最後這個暫存器的輸出端才是 z。
    * 所以訊號從 q 到 z 之間，多過了一次「時脈關卡」。

### 解法：
### Exams/ece241 2014 q4
* 將 z 移到 always 區塊外面，用 assign 賦值
* 修改後程式碼
  ```verilog
	module top_module (
    input clk,
    input x,
    output z
	);
    
    reg [2:0]q;
    
    always@(posedge clk)begin
        q[0] <= x ^ q[0];
        q[1] <= x & (~q[1]);
        q[2] <= x | (~q[2]);
    end
    assign z = ~(q[0] | q[1] | q[2]);

	endmodule
  ```
  * 硬體長相：因為 assign 是組合邏輯。
  * 實際電路：q[0], q[1], q[2] 的輸出線拉出來，直接接進一個實體的 NOR 閘，NOR 閘的輸出端直接就是 z 了。
    * 所以沒有任何額外的暫存器。只要 q 發生改變，訊號穿過 NOR 閘（僅有極微小的物理延遲），z 就會**立刻**跟著改變。

## 關鍵知識/詞彙：
### 再次分析時序、組合邏輯
### 時序邏輯（需要存狀態、記憶上一次的值）
* 用 always @(posedge clk) 搭配 reg 與 <=（non-blocking）。

### 組合邏輯（純運算、不需記憶，只想即時得到結果）
* 用 assign 搭配 wire 與 = （blocking）。

[回目錄](#toc)

---

<a id="m07d15"></a>

## 2026 年 7 月 15 日

## 今日進度：
### 資料：複習7/3 - 7/14內容。
### 刷題：複習 HDLBits 的 "Modules" 到 "Implement a JK flip-flop with only a D-type flip-flop and gates（Exams/ece241 2013 q7）"；完成 HDLBits - sequential logic。

## 遇到的困難與解決方案：
### 問題：
### Edgedetect（正邊緣偵測）
* 不理解邊緣偵測的核心硬體思想，最初思想為當clk正緣發生且有資料(in)輸入(資料為真)則邊緣偵測(pedge)為真。

### Edgecapture（邊緣捕獲暫存器）
<img width="647" height="232" alt="image" src="https://github.com/user-attachments/assets/87135924-2e42-482c-9537-fdf29bedc062" />

1. 問題一
	* 當 reset 訊號為高電位時，程式只會執行 if 裡面的 out <= 0。此時 else 裡面的 in_previous <= in 完全不會被執行！
	* 導致在 reset 期間，in_previous 保持在舊的值。一旦 reset 變回 0 的下一個瞬間，因為 in_previous 沒有跟著被重置或同步更新，會瞬間觸發一個錯誤的負邊緣訊號，導致輸出產生非預期的脈衝。
* 程式
```verilog
  	module top_module (
    input clk,
    input reset,
    input [31:0] in,
    output [31:0] out
	);
    
    reg [31:0]in_previous;
    
    always@(posedge clk)begin
        if(reset)begin
            out <= 0;
        end
        else begin
            out <= (~in) & in_previous;
            in_previous <= in;
        end
    end

	endmodule
```

2. 問題二
   * 第一次修正後，偵測後立刻歸零，但題目要求的是「捕獲並保持（鎖定）」，所以再次編譯錯誤
* 程式碼
  ```verilog
  module top_module (
    input clk,
    input reset,
    input [31:0] in,
    output [31:0] out 
	);
    
    reg [31:0] in_previous;
    
    always @(posedge clk) begin
        
        in_previous <= in; 
        
        if (reset) begin
            out <= 32'b0; 
        end
  		else begin
            out <= (~in) & in_previous; //只有在發生負邊緣的那一個週期 out 會是 1，下一個週期如果 in 維持 0（沒有新的邊緣），out 就會立刻自動變回 0。
        end
    end

	endmodule
  ```

### 解法：
### Edgedetect（正邊緣偵測）
* 題目需求：檢測當輸入信號從一個時鐘週期內的 0 變為下一個時鐘週期內的 1 。 應該在 0 變為 1 的時鐘週期之後，設置該位。
* 程式碼
  ```verilog
  module top_module (
    input clk,
    input [7:0] in,
    output [7:0] pedge
	);
    
    reg [7:0]in_previous; // 用來儲存「上一個週期」輸入值的暫存器
    
    always@(posedge clk)begin
        pedge <= in & (~in_previous); //今天的 pedge 等於：今天為 1 且 昨天為 0
        in_previous <= in; //將今天的輸入值存進去，變成昨天的狀態，更新狀態
    end

	endmodule
  ```

### 邊緣偵測的核心硬體思想 - 準備一個「昨天」的暫存器
* 硬體上偵測「變化」需拿「（現在）的數值」跟「（前一個週期）的數值」做對比
* 如題意：正邊緣偵測要求的是 - 只有在 in 從 0 變 1 的那一下 pedge 輸出 1，之後即使 in 繼續維持 1，pedge（輸出）也必須立刻降回 0
* 其他邊緣偵測：
  * 負邊緣偵測：只有在輸入 0 變 1 的那一下邊緣偵測輸出 1，之後即使輸入繼續維持 1，輸出也必須立刻降回 0
  * 雙邊緣偵測：在輸入 0 變 1 、 1 變 0 的那一下邊緣偵測輸出 1，之後即使輸入繼續維持 1，輸出也必須立刻降回 0

### Edgecapture（邊緣捕獲暫存器）
1. 修正一
   * 不管有沒有 reset，in_previous 每個週期都應該要把當前的 in 存下來，或者在 reset 時也將它清零/初始化。
* 程式碼
  ```verilog
  module top_module (
    input clk,
    input reset,
    input [31:0] in,
    output [31:0] out 
	);
    
    reg [31:0] in_previous;
    
    always @(posedge clk) begin
        in_previous <= in; //每個時脈週期都把當前的 in 存下來，避免 reset 撤銷時產生假的邊緣
        if (reset) begin
            out <= 32'b0;
        end
  		else begin
            out <= (~in) & in_previous; // 負邊緣偵測
        end
    end

	endmodule
  ```
2. 修正二
   * 利用 OR 來鎖定狀態，修正 out <= (~in) & in_previous; 這行
     ```verilog
     out <= out | ((~in) & in_previous);
     ```
   * 「現在的 out 等於原本的 out 狀態。」只要 out 的某個 bit 曾經變成了 1，因為 1 | 任何值 = 1，它就會鎖定在 1，不會自己掉回 0。
* 修正後程式碼
  ```verilog
  module top_module (
    input clk,
    input reset,
    input [31:0] in,
    output [31:0] out 
	);
    
    // 用來記錄「上一個週期」輸入值的 32-bit 暫存器
    reg [31:0] d_last;

    always @(posedge clk) begin
        // 每個時脈正邊緣，更新「昨天的值」
        d_last <= in;
        
        // 同步重置與捕獲邏輯
        if (reset) begin
            out <= 32'b0; // reset 優先，全部清零
        end
  		else begin
            // 若有下降沿就置 1，否則維持原狀（利用按位或 OR）
            out <= out | (~in & d_last);
        end
    end

	endmodule
  ```

## 關鍵知識/詞彙：
### 時序怎麼運作（以非阻塞賦值來看）
1. 當 posedge clk 來臨的一瞬間，pedge 會使用這一刻之前的 in 與 in_last 的舊值來做運算
2. 計算完 pedge 的同時，in_last 才會被更新為目前的 in
3. 這樣就在同一個時脈邊緣完成了「比較」與「存檔」兩個動作

### 範例 - Edgedetect（正邊緣偵測）時，in[0]的前一訊號為何？
<img width="607" height="153" alt="image" src="https://github.com/user-attachments/assets/28c5e5b1-9c17-43e9-a91a-50656969ae26" />

* 程式
  ```verilog
  module top_module (
    input clk,
    input [7:0] in,
    output [7:0] pedge
	);
    
    reg [7:0]in_previous; // 用來儲存「上一個週期」輸入值的暫存器
    
    always@(posedge clk)begin
        pedge <= in & (~in_previous); //今天的 pedge 等於：今天為 1 且 昨天為 0
        in_previous <= in; //將今天的輸入值存進去，變成昨天的狀態，更新狀態
    end

	endmodule
  ```
* 在剛上電或剛開始執行時，如果我們沒有做任何處理，in_previous 的值在硬體上是「隨機、未知的（Undetermined / X）」。
  
1. 如果完全不重置（不給初始值），會發生什麼事？
    * 在實際的 FPGA 或晶片剛接通電源（上電）的那一瞬間，所有的 D 暫存器（包括 in_previous）裡面的電晶體會隨機倒向某一邊。
    * 在硬體模擬（Simulation）中，in_previous 的初始值會是 X (Unknown，未知值)。
    * 此時如果 in[0] 輸入是 0，而 in_previous[0] 是 X，會導致你的輸出 out 也是 X。直到時脈經過了第一個上升沿，把 in 的值存進in_previous 之後，電路才會開始正常工作。
  
2. 在 Verilog 中，我們如何解決「第一個狀態未知」的問題？
    * 利用 reset 訊號進行「強制初始化」（最標準的做法）
    * 在宣告時直接給予預設值（FPGA 常用）
       ```verilog
       reg [7:0] in_previous = 7'b0; // 上電時自動載入為 0
       ```

### 邊緣捕獲的關鍵要求
* 一旦某個 bit 偵測到下降沿（從 1 變 0），該 bit 的輸出 out 就必須一直鎖定在 1。就算後面沒有新的下降沿、就算 in 訊號一直變來變去，out 也必須牢牢記住「曾經發生過下降沿」這件事，直到按下 reset 為止。

### 雙邊沿觸發器（Dual-edge）
1. 它是以「半個時脈週期（Half-Cycle）」為單位的延遲
   * 只要 clk 轉折一下（半個週期），資料就會被傳遞過去。
   * 所以它造成的延遲，在時間軸上被縮短成了半個時脈週期。這讓資料能以兩倍的速度（Double Data Rate, 如我們熟知的 DDR 記憶體）向前推進！
     
2. 「延遲」在硬體中其實是保護機制
   * 讓前面的組合邏輯有充足的時間去運算，最後穩定下來。
   * 等到 clk 邊緣（上升沿或下降沿）來臨，暫存器才會抓取當下最穩定的正確資料，並延遲到下一刻。

3. 今日範例
<img width="300" height="102" alt="image" src="https://github.com/user-attachments/assets/6bb186e6-b66c-4a64-97f6-f08b99a87d10" />

   ```verilog
   module top_module (
    input clk,
    input d,
    output q
	);
    reg q_pos;
    reg q_neg;

    // 上升沿時，把 (d ^ q_neg) 存進 q_pos
    always @(posedge clk) begin
        q_pos <= d ^ q_neg;
    end

    // 下降沿時，把 (d ^ q_pos) 存進 q_neg
    always @(negedge clk) begin
        q_neg <= d ^ q_pos;
    end

    // 最終輸出 q 永遠是兩個暫存器 XOR 的結果
    assign q = q_pos ^ q_neg;

	endmodule
   ```
   
   * 程式運作原理：
     * 當「上升沿」來臨時：q_pos 變成了 d ^ q_neg。此時輸出的 q = q_pos ^ q_neg 就變成了 (d ^ q_neg) ^ q_neg。根據 XOR 特性，兩個 q_neg 互相抵銷了！所以 q 瞬間變成了 d！
     * 當「下降沿」來臨時：q_neg 變成了 d ^ q_pos。此時輸出的 q = q_pos ^ q_neg 就變成了 q_pos ^ (d ^ q_pos)。同理，兩個 q_pos 互相抵銷了！所以 q 也瞬間變成了 d！

5. 應用
   * DDR 記憶體 (Double Data Rate SDRAM) ── 最著名的應用
     * 應用方式： 記憶體晶片與 CPU 之間的資料匯流排（Data Bus），就是利用雙邊沿觸發技術。
     * 效果： 如果記憶體時脈是 1600 MHz，傳統單邊沿（SDR）只能達到 1600 Mbps 的傳輸率；而改用雙邊沿觸發後，在同一個時脈下，傳輸率直接翻倍變成 3200 Mbps！這也是為什麼我們買記憶體時，標示的頻率通常是實際時脈的兩倍。

   * 行動裝置與綠色晶片 ── 節省 50% 的時脈功耗
     * 省電絕招：如果我們把晶片內部的 DFF 全部換成「雙邊沿觸發（DETFF）」，就可以將時脈頻率直接砍半（例如從 200 MHz 降到 100 MHz），但晶片的運算效能完全保持不變！
     * 效果： 時脈頻率減半，直接讓時脈樹的功耗省下將近一半，手機續航力大幅提升。

   * 高速序列傳輸介面 (SerDes / High-Speed Serial)
     * 應用方式： 為了降低晶片內部時脈產生器（PLL/DLL）的設計難度，工程師會讓發送端與接收端改用雙邊沿來抽樣資料。
     * 效果： 我們只需要產生 10 GHz 的時脈，就能傳輸 20 Gbps 的資料流，大大降低了高頻類比電路的設計門檻。

6. 問題 - 為什麼不把晶片裡的暫存器全部改成雙邊沿？
   * 對時脈「工作週期（Duty Cycle）」要求極苛刻：
     * 單邊沿觸發只看上升沿，所以時脈訊號是「High 佔 60%、Low 佔 40%」還是五五開，完全不影響系統運作。
     * 但雙邊沿觸發同時看兩邊。如果時脈工作週期不是完美的 50%，那麼「奇數週期」和「偶數週期」的時間長度就會不一樣，這會導致電路的時序分析（Static Timing Analysis）變得極其痛苦，非常容易出錯。

   * 硬體成本與設計難度：
     * 標準的 FPGA 或標準元件庫（Standard Cell Library）裡，雙邊沿暫存器的電路結構比單邊沿複雜得多（面積大、放線難），因此只會用在記憶體、傳輸介面等「最需要衝極速、省功耗的刀口上」。

[回目錄](#toc)

---

<a id="m07d16"></a>

## 2026 年 7 月 16 日

## 今日進度：
### 影片：[TT 小教室 Verilog RTL design 進階教學【Coding Style】- 【Synchronizer】](https://www.youtube.com/watch?v=U1ZQzLmoARM&list=PLuhWBQnV46Q92gAT-KvzdJUhBh3maNkFF)
### 刷題：完成 HDLBits - counters 的 Four-bit binary counter  到 slow decade counter。

## 遇到的困難與解決方案：
### 問題：
### slow decade counter
* 將同步致能訊號與同步、非同步 reset 觀念搞混

### 解法：
1. 非同步重置(Asynchronous Reset)
   * 運作機制： 只要重置按鈕一按下去，電路立刻歸零，完全不管時脈有沒有在跑
   * 優點：
     * 不需要時脈（Clock-less）： 晶片剛上電時，時脈產生器（PLL）可能還沒穩定（甚至根本還沒開始送時脈）。此時，非同步重置可以在沒有時脈訊號的情況下，直接把整顆晶片初始化到安全狀態
     * 節省面積： 大部分晶片底層的標準元件（Standard Cell）或 FPGA 的 D 暫存器，硬體內部本來就內建了一根「非同步重置」的實體接腳（Clear Pin）。直接使用它不需要額外的邏輯閘
   * 缺點：
     * 非同步釋放帶來的危機： 當你要放開重置（Reset Release）時，如果放開的瞬間剛好卡在時脈的上升沿，暫存器會陷入 「亞穩態（Metastability）」。這會導致晶片當機或輸出亂碼
       
2. 同步重置 (Synchronous Reset)
   * 運作機制： 重置訊號按下去後什麼事都不會立刻發生，必須等到 下一個時脈正緣 來臨，電路才會重置
   * 優點：
     * 百毒不侵： 因為它由 clk 統一過濾，所以重置訊號上的毛刺（Glitches，小雜訊）會被時脈自動濾除
     * 100% 同步： 整個晶片的所有暫存器都在同一個時脈緣一起重置、一起釋放，絕對不會有亞穩態問題，時序分析（STA）非常簡單
   * 缺點：
     * 必須有時脈： 如果時脈因為意外停掉（Clock Gate 關閉或 PLL 沒準備好），這個重置就完全失效了。
     * 浪費電路面積： 如果硬體暫存器本身沒有同步重置腳位，編譯器必須在 D 暫存器的輸入端前多塞一個 AND 閘來實現同步重置，這會增加晶片面積和延遲

## 關鍵知識/詞彙：
### 一、Coding Style
1. 訊號取名
   * 取名規則：
     * 名字要有意義，讓大家都看得懂訊號代表的意思。
     * input: i_xxx
	 * output: o_xxx
     * wire: w_xxx
     * reg: r_xxx
     * state machine: *_ cs, *_ curr_state, *_ ns, *_ next_state
     * 訊號、10、module名稱用小寫；常數、parameter、define用大寫。
     * 傳輸訊號名稱加上prefix(前綴)，o_aa2bb _* 代表從block“aa”到block“bb”的訊號
     * *_ n或 *_ b代表active low訊號
     * 一個檔案一個module，檔名就是module name
     * instant name建議是u_module_name
   * 避免使用
     * n+數字、n123等
     * vdd、gnd、vss保留給power、ground使用

2. always block
   * Combionational Logic
     ```verilog
     always @ (*) begin
		// logic uses blocking "="
	 end
     ```
   * Sequential logic
     ```verilog
     always @ (posedge i_clk or negedge i_rst_n) begin
	 	if (!i_rst_n) begin
	 	//reset the DFF
	 	end
     	else begin
	 	// DFF logic uses non-blocking " <= "
	 	end
	 end
     ```
   * RTL裡不要用任何#delay
   * Combinational就是這個cycle出值；Sequential就是下一個cycle出值
   * 避免combinational loop（把自己產生的組合邏輯又餵回給自己用來產生那個邏輯）

3. DFF（D Flip-flop）
   ```verilog
   always @ (posedge i_clk or negedge i_rst_n) begin
   		if (!i_rst_n)
   			//reset the DFF
   		else if
   		// DFF logic uses non-blocking " <= "
   end
   ```
   * 注意DFF的clock和reset是誰
   * DFF要有reset，條件要寫滿，以免變成Latch
   * clock和非同步reset在scan時一定要可控(controllable)，如果不行要加scanmux
   * 盡量整個design都用一樣的clock edge
   * 盡量避免 clock 連到 DFF 的 data pin
   * 注意發送端和接收端的 clock 是否一樣，不一樣要處理 CDC（clock domain crossing）的問題
   * 最後一個else最好不要賦新值（assign 回自己或完全不寫），這樣可以讓合成工具自動插入clock gating
   * DFF array太寬和太深時（例如超過1000個DFFs）建議改用memory，面積比較划算，繞線比較沒問題。e.g.reg[255:0]r_array[1024];
     
4. State Machine
   ```verilog
   parameter IDLE = 1'b0;
   parameter RUN = 1'b1;

   always @ (posedge i_clk or negedge i_rst_n) begin
   		if (!i_rst_n)
   			r_xxx_cs <= IDLE;
   		else
   			r_xxx_cs <= r_xxx_ns;
   end

   always @(*) begin
   		case (r_xxx_cs)
   		IDLE:
   			if (i_start) r_xxx_ns = RUN;
   			else r_xxx_ns = IDLE;
   		RUN:
   			if (i_stop) r_xxx_ns = IDLE;
   			else r_xxx_ns = RUN;
   			default: r_xxx_ns = IDLE;
   		endcase
   end
   ```
   * States 用 parameter 定義
   * current state要有 reset 條件
   * current state 在 non-blocking 的 always block 裡 assign 成 next state
   * next state 在 blocking 的 always block 裡用 case 靠 current state 來決定
   * 每一個 state 都要寫到，先寫跳出當下 state 的條件，最後一個 else 就是停留在當下的 state
   * next state 記得加上 default 條件，回到 IDLE 狀態

5. Block 之間
   * input signals通常可以直接用，但邏輯不要太深，除非 timing 真的很差，再 Flop 後使用
   * output signals 建議 Flop 後再給其他blocks
   * 不要把邏輯寫在 pin 的連接上 e.g.i_a(w_b&w_c);
   * 整個 design 都用到的常數用 define 定義，部分design的參數用 parameter 傳遞
   * 善用前輩設計好的design，例如FIFO、synchronizer。
   * 善用comment，尤其在input/output上，讓別人也看得懂意思。

### 二、Synchronizer
1. 簡介、用途
  * 同步器，Synchronizer是SoC裡常見的元件
  * 處理不同clock之間的訊號接收
  * 同步數位電路都是由clock驅動，電路在同一個時鐘邊沿(clock edge)工作
  * SoC裡可以有許多不同步的時鐘，有得快，有得慢
  * 訊號需要從某一個時鐘域(Clock domain)傳遞到另一個時鐘域，術語稱為 CDC(Clock Domain Crossing)，就需要同步器。

2. Setup Time & Hold Time
<img width="912" height="400" alt="image" src="https://github.com/user-attachments/assets/c93d6b8b-74d1-4ae3-84a4-b7cb89a23bd4" />
 
3. Metastability（亞穩態）
<img width="699" height="239" alt="image" src="https://github.com/user-attachments/assets/bc8d7b65-5a4a-4a4f-85c1-f6b5bd0f2cbc" />
<img width="502" height="330" alt="image" src="https://github.com/user-attachments/assets/fd4bec73-800b-4167-a471-5bc3d61a4073" />

   * 當一個DFF的 setup time 或 Hold time 不滿足時，它的Q將"不可預測"，稱為 Metastability 亞穩態。
   * 沒有辦法可以"完全"解決，只能大幅度降低產生的機率。
   * MTBF(mean time between failure)意思是發生兩次錯誤之間的間隔，這個指標常用來衡量CDC的情形，越大越好（代表隔了很長一段時間才發生下一次錯誤）。   

[回目錄](#toc)

---

<a id="m07d17"></a>

## 2026 年 7 月 17 日

## 今日進度：
### 影片：[TT 小教室 Verilog RTL design 進階教學【Memory】](https://www.youtube.com/watch?v=U1ZQzLmoARM&list=PLuhWBQnV46Q92gAT-KvzdJUhBh3maNkFF)
### 刷題：完成 HDLBits 的 "counter 1-12" 到 "4-digit BCD counter (Countbcd)"；待完成 "12-hour clock"。

## 遇到的困難與解決方案：
### 問題：
### 4-digit BCD counter (Countbcd)
* q[15:0]個別拆成4個bit（q[3:0]、q[7:4]...、q[15:12]）計算的用意為何
<img width="938" height="230" alt="image" src="https://github.com/user-attachments/assets/bacd286d-dcd8-42c1-a779-9a115c71b3da" />

* 原程式碼
  ```verilog
  module top_module (
    input clk,
    input reset,   
    output [3:1] ena,
    output [15:0] q);
    
    
    assign ena[1] = q[3:0] == 4'd9; //當個位數字counter數到9，十位數字counter致能
    assign ena[2] = (q[3:0] == 4'd9 && q[7:4] == 4'd9);//當個位、十位數字counter數到9，千位數字counter致能
    assign ena[3] = (q[3:0] == 4'd9 && q[7:4] == 4'd9 && q[11:8] == 4'd9 );//當個位、十位、百位數字counter數到9，千位數字counter致能
    
    //構建個、十、百、千位數字counter
    counter10 inst0(
        .clk(clk),
        .reset(reset),
        .enable(1), //個位數字永遠致能
        .q(q[3:0])
    );
    
    counter10 inst1(
        .clk(clk),
        .reset(reset),
        .enable(ena[1]),
        .q(q[7:4])
    );
    
    counter10 inst2(
        .clk(clk),
        .reset(reset),
        .enable(ena[2]),
        .q(q[11:8])
    );
    
    counter10 inst3(
        .clk(clk),
        .reset(reset),
        .enable(ena[3]),
        .q(q[15:12])
    );
    

	endmodule

	module counter10( //構建0 到 9 的計數（BCD 計數器）
    	input clk,
    	input reset,
    	input enable,
    	output reg [3:0] q);
    
    	always@(posedge clk)begin
        	if(reset)begin
            	q <= 4'd0;
        	end
        	else if(enable)begin  
            	q <= (q < 4'd9) ? q + 4'b0001 : 0;
        	end
    	end

	endmodule
  ```
### 解法：
### 4-digit BCD counter (Countbcd)
* 這題考的是 BCD（Binary-Coded Decimal，二進位碼十進位）。簡單來說，這是一種「**用二進位的外殼，強行裝載十進位靈魂**」的設計方式。
* 如果你**不拆開**，直接把 q 當成一個普通的 16-bit 二進位計數器，對人類習慣的十進位顯示器（例如七段顯示器）來說**必須額外寫一個極其複雜的「二進位轉十進位（Binary to BCD）」數學電路**，會大幅消耗晶片的面積與效能。
* 拆開計算有三大優勢：
  * 4位元剛好裝得下數字 9
  * 直覺對應人類的顯示介面（晶片外面負責接「七段顯示器」的電路，完全不需要做任何數學運算，直接顯示對應數字）
  * 硬體設計的「模組化與級聯」（只需要設計一個 counter10 子模組（只管 0~9），然後複製 4 次（個、十、百...），再用組合邏輯（ena）把他們串起來）- 分治法（Divide and Conquer）

## 關鍵知識/詞彙：
### Exams/ece241 2014 q7a - Design a 1-12 counter
<img width="943" height="481" alt="image" src="https://github.com/user-attachments/assets/378391f6-addb-4e2c-971a-c945ba41638a" />

* 程式碼：
  ```verilog
  module top_module (
    input clk,
    input reset,
    input enable,
    output [3:0] Q,
    output c_enable,
    output c_load,
    output [3:0] c_d
	); //

	//實例化題目提供的 4-bit 內建計數器
    count4 my_counter(
        .clk(clk),
        .enable(c_enable),
        .load(c_load),
        .d(c_d),
        .Q(Q)
    );
    assign c_enable = enable; //產生要送往子模組 count4 的控制訊號
    assign c_load = reset | ((Q == 4'd12) && enable); // 當 reset 為 1，或者（目前是 12 且 enable 為 1 要往上加時），就要觸發 load
    assign c_d = 4'd1; //c_load為 1 時動作，不論是 reset 還是從 12 回彈，目標值都是 1

	endmodule
  ```

### Exams/ece241 2014 q7b - create a digital wall clock
<img width="943" height="296" alt="image" src="https://github.com/user-attachments/assets/0944c545-e2cf-414b-90e9-0960f35a4a58" />

* 程式碼：
  ```verilog
  module top_module (
    input clk,
    input reset,
    output OneHertz,
    output [2:0] c_enable
	); // 
    
    wire [3:0]q0, q1, q2;
    
    assign c_enable[0] = 1'd1; //個位數計數永遠致能
    assign c_enable[1] = (q0 == 4'd9); //個位數數到9，十位計數致能
    assign c_enable[2] = (q0 == 4'd9 && q1 == 4'd9);////個位數數到9，十位數數到9，百位計數致能

  //構建 3 台counter
    bcdcount inst0(
        .clk(clk),
        .reset(reset),
        .enable(c_enable[0]),
        .Q(q0)
    );
    
    bcdcount inst1(
        .clk(clk),
        .reset(reset),
        .enable(c_enable[1]),
        .Q(q1)
    );
    
    bcdcount inst2(
        .clk(clk),
        .reset(reset),
        .enable(c_enable[2]),
        .Q(q2)
    );

    assign OneHertz = (q0 == 4'd9 && q1 == 4'd9 && q2 == 4'd9 ); //當數字為999時輸出1，每隔1000 cycle出現999一次，觸發一次（1Hz）之後就歸0正好1000Hz/1000=1Hz
    
	endmodule
  ```

### Memory
1. 簡介
   * SoC裡必要的元件
   * 用來"記憶"：資料、計算過程、狀態等
   * 所占的面積甚至可以超越組合邏輯的面積
   * 設計數位電路時需要考慮：
     * 儲存的架構：用哪一種型態的儲存器？分享還是專用？
     * 如何讀寫資料：1讀1寫、2讀、2寫、只讀不寫
     * bandwidth是否滿足throughput：每個 cycle 能獲得多少資料？
     * Latency（延遲）: 1 cycle, 2 cycles, ...
     * 接口的規範：AXI；push／pop；rd_en／wr_en

2. Memory 型態

| 型態 | 每個cycle讀/寫 | Reset | Latency | 速度 | 面積 | 功耗 |
| --- | --- | --- | --- | --- | --- | --- |
| DFF Array | N讀N寫 | 1 cycle | 0 | 最快 | 最大 | 最大 |
| FIFO | 1讀1寫 | 1 | 0/1 | 次快 | 大 | 大 |
| 1 port SRAM | 1讀 or 1寫 | N | 1 | 快 | 小 | 小 | 
| 2 port SRAM | 1讀1寫 | N | 1 | 可 | 中 | 中 |
| Dual port SRAM | 1讀1寫 or 2讀 or 2寫 | N/2 | 1 | 慢 | 大 | 大 |
| ROM | 1讀 | 不能 | 1 | 慢 | 小 | 小 |
* N：儲存空間的深度

3. DFF Array
   * 宣告一個2-Dimensional reg就是一個DFF array
     * reg [WIDTH-1:0] dff_array[DEPTH];
     * WIDTH是這個array的寬度：用位寬選
     * DEPTH是這個array的深度：用地址選
   * 每個clock cycle都可以讀寫任一個地址的任意位寬
   * rd _* /wr _* 可以擴充組數增加bandwidth
   * 寫：
     ```verilog
     generate
	 for (geni=0; geni<`DEPTH; geni=geni+1) begin
     always @(posedge i_clk or negedge i_hrst_n) begin
	 	if (~i_hrst_n)
	 		dff_array[geni] <= 1'b0;
	 	else if (wr_en && (wr_addr == geni))
	 		dff_array[geni] <= wr_data;
     		end
     	end
     endgenerate
     ```
     * 讀：
       ```verilog
       assign rd_data = dff_array[rd_addr];
       ```
     * 在設計時深度不要太大（想像讀取時是一個巨大的MUX去選出要讀取的data），通常建議 [WIDTH]*[DEPTH] 不要上萬
   
4. FIFO（First in First out）
   * 有一個入口和一個出口，一進一出，先進先出的儲存元件
   * 讀是pop；寫是push；與clock同步
   * 有read/write兩個同步的指標(rd_ptr/wr_ptr)，ptr是指pointer
   * push：(wr_ptr + 1) % (FIFO_DEPTH) //寫入之後再把 wr_ptr + 1
   * pop: (rd_ptr + 1) % (FIFO_DEPTH) //讀取之後再把 rd_ptr + 1
   * rd_ptr == wr_ptr：FIFO是空的(empty) //**資料無法pop**，會造成"underflow"
   * rd_ptr == (wr_ptr+1)%(FIFO_DEPTH)：FIFO 是滿的(full) //**資料無法再push**，會造成"overflow"
   * diff是FIFO裡資料的個數。選擇性的output
   * FIFO內部可以使用DFF array實現，也可以使用2port SRAM實現。
   * I/O宣告：
     ```verilog
     module fifo
	 #(
     parameter FIFO_WIDTH = 16,
	 parameter FIFO_DEPTH = 4,
	 parameter FIFO_DEPTH_BW = 2
     )
     
	 (
	 input i_clk,
	 input i_hrst_n,
	 output o_empty,
	 output o_full,
	 output [FIFO_DEPTH_BW:0] o_diff,
	 input i_push,
	 input [FIFO_WIDTH-1:0] i_push_data,
	 input i_pop,
	 output [FIFO_WIDTH-1:0] o_pop_data
     );
     ```

5. SRAM
   * static random-access memory 靜態隨機存取記憶體
   * 用在需要"大量儲存資料"或是"計算過程與結果"的地方
   * 只要保持通電，儲存的資料就可以恆常保持，斷電後，SRAM儲存的資料就消失
   * 廠商提供Memory Compiler，生成不同種類的SRAM給不同的應用
   * 通常單片SRAM都有長寬比例與最大值的限制
    
6. 應用方式
   *  DFF array：
     * 隨時存取大量的資料、超高頻寬、超小Latency
     * 儲存的資料量不大，例如小於1萬bits
       
   * FIFO
     * 資料排隊依序傳送
     * 可以適當增加bandwidth，一次push或pop多筆資料
     * 非同步FIFO可以處理CDC問題

   * 1 port SRAM
     * 同一週期只需1讀或1寫的操作
     * 節省面積
       
   * 2 port SRAM
     * 同一週期需要1讀且1寫的操作
     * 加大位寬以增加頻寬
     * 處理CDC問題
     * 節省面積
     * Timing 較差
       
   * Dual port SRAM
     * 同一週期需要2讀或2寫的操作
     * 先進製程(<40nm)盡可能避免使用此類型
     * 面積大

   * ROM
     * 事先決定內容，不可改
     * 斷電後內容不消失
     * CPU Boot ROM：開機CPU就去讀（例如：初始化）

### 待完成
```verilog
module top_module(
    input clk,
    input reset,
    input ena,
    output pm,
    output [7:0] hh,
    output [7:0] mm,
    output [7:0] ss); 
    
    wire [5:0] c_enable;
    assign c_enable[0] = 1'b1;
    assign c_enable[1] = (s0[3:0] == 9);
    assign c_enable[2] = (s0[3:0] == 9 && s1[7:4] == 5);
    assign c_enable[3] = (s0[3:0] == 9 && s1[7:4] == 5 && m0[3:0] == 9);
    assign c_enable[4] = (s0[3:0] == 9 && s1[7:4] == 5 && m0[3:0] == 9 && m1[7:4] == 5);
    assign c_enable[5] = (s0[3:0] == 9 && s1[7:4] == 5 && m0[3:0] == 9 && m1[7:4] == 5 && h0[3:0] == 9);
    assign pm = (s0[3:0] == 9 && s1[7:4] == 5 && m0[3:0] == 9 && m1[7:4] == 5 && h0[3:0] == 1 && h1[7:4] == 1);
    
    counter9 s0(
        .clk(clk),
        .reset(reset),
        .enable(c_enable[0]),
        .ss(ss[3:0])
    );
    
    counter5 s1(
        .clk(clk),
        .reset(reset),
        .enable(c_enable[1]),
        .ss(ss[7:4])
    );
    
    counter9 m0(
        .clk(clk),
        .reset(reset),
        .enable(c_enable[2]),
        .mm(mm[3:0])
    );
    
    counter5 m1(
        .clk(clk),
        .reset(reset),
        .enable(c_enable[3]),
        .mm(mm[7:4])
    );
    
    counter9 h0(
        .clk(clk),
        .reset(reset),
        .enable(c_enable[4]),
        .hh(hh[3:0])
    );
    
    counter2 h1(
        .clk(clk),
        .reset(reset),
        .enable(c_enable[5]),
        .hh(hh[7:4])
    );

endmodule

module counter9(
    input clk,
    input reset,
    input enable,
    output reg [3:0] q);
    
    always@(posedge clk)begin
        if(reset)begin
            q <= 4'd0;
        end
        else if(enable)begin  
            q <= (q < 4'd9) ? q + 4'b0001 : 0;
        end
    end
    
endmodule

module counter5(
    input clk,
    input reset,
    input enable,
    output reg [3:0] q);
    
    always@(posedge clk)begin
        if(reset)begin
            q <= 4'd0;
        end
        else if(enable)begin  
            q <= (q < 4'd5) ? q + 4'b0001 : 0;
        end
    end
    
endmodule

module counter2(
    input clk,
    input reset,
    input enable,
    output reg [3:0] q);
    
    always@(posedge clk)begin
        if(reset)begin
            q <= 4'd0;
        end
        else if(enable)begin  
            q <= (q < 4'd2) ? q + 4'b0001 : 0;
        end
    end
    
endmodule
```

[回目錄](#toc)

---

<a id="m07d21"></a>

## 2026 年 7 月 21 日

## 今日進度：
### 資料：複習7/3 - 7/17內容。
### 刷題：複習 HDLBits 7/3 - 7/17 進度。

[回目錄](#toc)

---

<a id="m07d23"></a>

## 2026 年 7 月 23 日

## 今日進度：
### 資料：利用網路資源學習Vivado - How to use vivado for Beginners by Anand Raj
### Vivado：嘗試在 Vivado 上寫簡單半加器模型並模擬測試

## 今日成果探討：
### half-adder
* Design sources
```verilog
module half_adder(

input a,b,
output carry,
output sum

    );
    
    assign sum = a ^ b;
    assign carry = a & b;
    
endmodule
```

* Simulation sources
```verilog
module half_adder_tb();

reg t_a, t_b; //輸入用reg
wire Sum, Carry; //輸出用wire

// 實例化
half_adder inst0( 
    .a(t_a),
    .b(t_b),
    .sum(Sum),
    .carry(Carry)
);
```

* 模擬結果
<img width="780" height="415" alt="image" src="https://github.com/user-attachments/assets/b1f33562-5125-4ad4-8991-89a545118c93" />

## 關鍵知識/詞彙：
### Testbench（測試平台）
1. 提供驅動訊號（時脈與輸入資料）
* 硬體電路是不會自己運作的。Testbench 可以模擬真實世界中的外部輸入例如：
	* 自動生成規律震盪的 Clock（時脈）
    * 觸發系統開機的 Reset（重置訊號）
    * 按時間順序餵入各種測試資料（如 10ns 時輸入數字 5，20ns 時輸入數字 10）

2. 驗證邏輯功能（不用每次都燒錄進晶片）
* 將代碼燒錄進 FPGA 晶片通常需要花費 幾十分鐘到數個小時
    * 沒有 Testbench： 每改一行代碼，就要花一小時燒錄，再用示波器抓訊號，效率極低
    * 使用 Testbench： 在電腦上跑模擬只需要幾秒鐘，就能透過波形圖（Waveform）即時查看晶片內部的每一個運算結果

3. 自動化測試與自我檢查（Self-Checking）
* 可以寫入預期結果（Golden Model），當電路輸出錯誤時，Testbench 會自動在終端機列印

4. Testbench 與一般RTL電路的差別

| 特性 | 一般 RTL 電路 (Design) | 測試平台 Testbench |
| --- | --- | --- |
| 最終去處 | 會被合成門陣列，燒錄進晶片 | 只在電腦軟體中執行，不會變成實體晶片 |
| 最終去處 | 嚴格，只能寫「可合成 (Synthesizable)」語法 | 寬鬆，可以使用延遲 #、印出文字 $display 等模擬專用語法 |
| 輸入輸出 | 有 input 與 output ports（腳位） | 沒有 ports（最外圍封閉的虛擬測試環境）|

### Testbench 基本語法
1. 時間單位與精度 (``timescale`)
* 放在檔案最開頭，用來指定 # 代表多少時間
```verilog
`timescale 1ns / 1ps  
// 前者 1ns 表示單位（#10 代表 10ns）
// 後者 1ps 表示模擬精度（可精確到 0.001ns）
```

2. 模組宣告（無 Input / Output 腳位）
* Testbench 是一個封閉的虛擬測試環境，所以不需要定義 Port 腳位
```verilog
module tb_example();  /
    // 裡面存放訊號與測試邏輯
endmodule
```

3. 訊號型態宣告 (reg 與 wire)
* 對應你要測試的主電路（UUT, Unit Under Test）：
  * reg：用來連接主電路的 input（由 Testbench 賦值與控制）
  * wire：用來連接主電路的 output（接收主電路輸出的結果，用於觀察波形）
```verilog
reg        clk;     // 輸入給主電路的時脈
reg        rst_n;   // 輸入給主電路的重置
reg  [7:0] data_in; // 輸入給主電路的資料

wire [7:0] data_out;// 接收主電路的輸出
```

4. 實例化主電路 (Instantiation)
```verilog
// 格式：主電路名稱 實體名稱 (.主電路腳位(Testbench訊號))
my_design uut (
    .clk     (clk),
    .rst_n   (rst_n),
    .in_a    (data_in),
    .out_b   (data_out)
);
```

5. 時脈 (Clock) 生成
* 模擬器裡沒有實體晶片的震盪器，必須自己寫邏輯來產生 clk
```verilog
// 方式 A：使用 initial 與 forever（最常見）
initial begin
    clk = 0;
    forever #10 clk = ~clk; // 每 10ns 翻轉一次，產生 50MHz 的時脈（週期 20ns）
end

// 方式 B：使用 always
initial clk = 0;
always #10 clk = ~clk;
```

6. 測試流程控制 (initial 區塊與 # 延遲)
* initial 裡面的程式碼只會從第 0 秒開始執行一次，並且由上到下依序執行。# 代表等待的時間
```verilog
initial begin
    // 1. 初始化訊號
    clk     = 0;
    rst_n   = 0;  // 觸發低電位重置
    data_in = 8'd0;

    // 2. 等待 50ns 後解除重置
    #50;
    rst_n   = 1;

    // 3. 依序給予測試資料
    #20; data_in = 8'd15;  // 20ns 後把 data_in 改成 15
    #20; data_in = 8'd42;  // 再過 20ns 改成 42
    #100;

    // 4. 結束模擬
    $finish; 
end
```

7. 文字列印與監控系統任務 ($display, $monitor)
* 類似 C 語言的 printf，可以在 Vivado 下方的 Tcl Console 視窗印出文字資訊，方便快速除錯
  * $display：程式執行到該行時只印出一張單點資訊
  * $monitor：只要監控的變數有變化，就會自動印出來（常用於即時追蹤）
```verilog
initial begin
    // 當 data_in 或 data_out 發生改變時，自動印出時間與數值
    $monitor("Time=%0t ns | in=%d | out=%d", $time, data_in, data_out);
end

initial begin
    #100;
    $display("模擬結束！當前 data_out 為：%d", data_out);
end
```

8. 自動檢查輸出 (if - else 與 $fatal)
* 可以寫邏輯讓 Testbench 自己比對輸出是否正確，省去親自看波形的麻煩。
```verilog
#20;
if (data_out !== 8'd57) begin
    $display("錯誤：計算結果不符合預期！");
    $finish; // 或者使用 $fatal; 強制終止模擬
end else begin
    $display("正確！結果符合 57");
end
```

[回目錄](#toc)

---

<a id="m07d24"></a>

## 2026 年 7 月 24 日

## 今日進度：
### 影片：[財經村長 - 如何面試上一線數位IC公司 II](https://www.youtube.com/watch?v=Xo0VADH-yX4&t=1448s)

## 關鍵知識/詞彙：
### 亞穩態深度解析
<img width="347" height="207" alt="image" src="https://github.com/user-attachments/assets/74ab4088-2dd4-44e8-999e-9b247d2b1e2c" />

1. 為何會發生：
   * 對 DFF 而言，clock edge 附近有兩個限制：
     * Setup time：clock edge 前資料要先穩定一段時間
     * Hold time：clock edge 後資料還要再穩定一段時間
   * 如果 D 在這個視窗內跳動（setup/hold violation），FF 內部的兩個反相器回授會被推到一個「平衡點」附近，進入亞穩態，Q 輸出無法預測。

2. 最常見的發生場景：
   * Clock Domain Crossing（CDC）：非同步訊號或另一個 clock domain 的訊號，進入本 domain 直接被 FF 取樣，最易觸發亞穩態。
   * 非同步 Reset/Interrupt 解除：reset deassert 或外部中斷若沒有同步處理，也會在 clock edge 附近發生問題。

3.解決方案：
* 單 bit：2-FF Synchronizer（最常見）
   *用兩個站存器讓 Data 有時間充放電，接收較穩定的資料，適用場景 1bit
   * 把非同步訊號先送進兩級 FF（同一個 clock）：async_in -> FF1 -> FF2 -> sync_out。FF1 可能亞穩，但大多在下一拍前收斂；FF2 取到的就穩很多。
   * 設計簡單、overhead 低，是標準做法。（降頻、將兩邊頻率改為倍數關係...）
* 多 bit 資料：需更完整機制
   * 多 bit 不能只用 2-FF，需要：握手協議（valid/ready、req/ack）、Async FIFO（含 Gray code 指標）、或 source-synchronous 架構，確保資料整體一致性
* 硬體選型與時序餘裕
   * 選用 library 中 metastability-hardened flop、降頻、改善 clock 品質、降低抖動、增加 slack，從根本降低亞穩態發生機率（以 MTBF 指標衡量）。

### CDC : Clock Domain Crossing 跨時鐘域
1. 簡介：
   * 指一個訊號或資料從 Clock A 的邏輯，跑到 Clock B 的邏輯，而且 A、B 的時鐘彼此不同步（頻率不同或相位不固定）。因為取樣點不受控，容易引發多種嚴重問題。

2. 狀況類型
   * 亞穩態（Metastability）
     * B 域的 FF 在某個 clock edge 取樣到「正在變化」的 A 域訊號，Q 可能晚很久才穩定，導致下一級邏輯誤判。這是 CDC 最根本的危險。
   * 資料撕裂（Multi-bit Tearing）
     * 多位元資料若各 bit 不是同時穩定，B 域可能抓到「一半舊值、一半新值」，形成根本不存在的數值，造成邏輯錯誤。
   * 事件丟失/重複（Pulse Crossing）
     * A 域的一個短脈波，在 B 域可能太窄被漏掉；或因為同步過程被延長而被看成兩次事件，導致功能異常。（快傳至慢：資料遺失；慢傳至快：重複執行）

3. 設計原則
   * 在現代 SoC 設計中，CDC 問題是導致晶片流片失敗的常見原因之一。正確的 CDC 處理策略（同步器、握手、FIFO）必須在架構設計階段就明確規劃，而非事後修補。

### Async FIFO 設計：Gray Code 指標的重要性
<img width="482" height="311" alt="image" src="https://github.com/user-attachments/assets/881d502d-0645-4a13-8445-bd297fb20372" />

1. 簡介
   * 是解決多 bit CDC 問題的標準方案，其核心挑戰在於讀指標（在讀 clock 域）與寫指標（在寫 clock 域）需要跨越 clock domain 比較。

2. 使用 Gray Code 的關鍵原因：
   * Gray Code 相鄰數值只有 1 bit 改變，即使在 CDC 過程中發生亞穩態，最多只影響 1 bit，確保指標比較的正確性。
   * 而 Binary Code 相鄰值可能多個 bit 同時改變，CDC 過程中可能讀到中間過渡值，造成 FIFO full/empty 判斷錯誤。

3. 注意事項
   * Full Flag／Empty Flag產生
   * 深度選擇
     * 需根據兩個 clock 的頻率差與突發資料量計算。預留足夠的 margin 以容納同步延遲（通常 2~3 個 cycle）。

### 低功耗設計（Low Power Design）
1. 時脈閘控技術（Clock Gating）
   * 通常運用在邏輯合成期間。其中的暫存器（flops）被優化成時脈閘控結構，進而節省了多工器（MUX）的面積，並減少整個時脈網路（clock net）的開關活動。
   * 根據動態功率方程式 <img width="188" height="25" alt="image" src="https://github.com/user-attachments/assets/d37f2729-0db1-4434-9320-cd81f2a23d2a" />
   ，時脈閘控的目標是：
     * 降低電容負載（透過面積減少）
     * 減少開關活動因子（關閉不必要的翻轉）
   * 特性與適用場景：
     * 優點：技術簡單、易於實現，大多數 EDA 工具與標準流程均支援，幾乎零風險。
     * 缺點：需依賴邏輯合成工具執行優化，工程師需正確撰寫 RTL 並設定合成條件。
     * 適用：模塊在部分時間不需要運作時，閘控其 clock，避免無效翻轉消耗動態功率。
     * 典型節省：通常可降低整體動態功耗 20%~40%，視設計而異。 

2. 多電壓技術（Multi Voltage / Voltage Islands）
<img width="474" height="317" alt="image" src="https://github.com/user-attachments/assets/35622b49-701c-4446-a534-8f1631b51acd" />

   * 藉由性能特性來區分晶片功能的技術。晶片上某個模塊是高性能的（需要較高電壓以達到速度要求），而其餘部分性能較低，可使用較低電壓運作。
   * 高電壓高頻率的地方使用自己的能耗，低電壓低頻率的地方使用自己的能耗。
   * 根據功率方程式，電壓降低，靜態與動態功耗均降低，因此低性能模塊使用低電壓可顯著節省功耗。
   * 設計複雜度
     * 電壓島（Voltage Islands）：不同電壓域在 layout 上的物理區域劃分
     * Level Shifter（LS）：不同電壓交叉點必須插入電壓位準偏移器，確保訊號電平相容
     * 需要在不同電壓特性下分別分析各模塊的時序、功耗與可靠性
     * UPF（Unified Power Format）或 CPF 格式描述電源意圖

3. 電源閘控技術（Power Gating）
<img width="432" height="318" alt="image" src="https://github.com/user-attachments/assets/8086a184-b5a3-413d-b5cb-ea78cd5c494f" />

   * 如同多電壓技術，晶片上的功能被區分開來，但此技術在功率區域的電源連接了電源開關（Power Switch），可以有效地完全關閉一個模塊的電源。
   * 功率方程式中，將電壓歸零也會使功耗歸零，進而在模塊關閉時同時節省靜態與動態功率，是所有技術中節能效果最佳的。
   * 必要設計元素
     * 電源開關（Power Switch）：控制模塊電源的 ON/OFF
     * 隔離閘（Isolation Gate）：電源關閉時，提供電源區域邊界一個已知狀態（通常為 0 或 1），避免浮接訊號影響其他模塊
     * 電源管理單元（PMU）：控制電源開關與隔離單元的致能訊號，確保斷電與通電有正確的啟動順序
     * 電源狀態表：定義所有電壓 ON/OFF 的狀態組合
   * 當關閉時，module 裡面的每個模組都有自己的 state ，須妥善傳輸與保存（還是須讓下一個module知道狀態）

4. 電源閘控時的保存狀態（State Retention）
<img width="489" height="347" alt="image" src="https://github.com/user-attachments/assets/f4ba1e1e-6ce0-410b-8aa4-69925c1ee50f" />

   * 狀態保存技術（或稱暫存器保存技術，Register Retention）是一種與電源閘控配合使用的技術。在每個關閉的模塊中，當模塊為 OFF 狀態時，模塊中部分或全部的暫存器會保存其原先的數值。當模塊通電時，之前保存的數值就會被恢復。
   * 若不保存狀態，模塊重新上電後必須從 INIT 狀態重新執行，耗費額外的時間與功率。保存狀態可以讓模塊快速恢復至斷電前的運作狀態，大幅縮短喚醒時間，對需要頻繁睡眠/喚醒的應用（如手機 SoC）至關重要。
   * 實現需求：
     * 元件資料庫中需有保存型暫存器（Retention Flop），具備額外的 Shadow Register 儲存保存值
     * PMU 訊號控制序列中需加入 SAVE / RESTORE 訊號
     * 在斷電前執行 SAVE，上電穩定後執行 RESTORE，確保順序正確
     * UPF 中需明確指定哪些 FF 需要 retention 屬性
     * Retention Flop 與普通 Flop 的差異：
       * Retention Flop 內部有一個由獨立低功耗電源供電的 shadow latch，在主電源關閉時保存資料，主電源恢復後再還原。

### Stuck-at Fault 可測性分析
1. 通常為晶片 Tape out 回來之後有些Pattern要打，確定晶片有無問題
2. 測試概念：
   * 要偵測 Stuck-at 1，需要讓正常電路輸出 0，若輸出為 1 則表示有故障。要偵測 Stuck-at 0，則需讓正常輸出為 1。若電路結構上無法讓故障點呈現正確值，即為不可測故障。

[回目錄](#toc)

---

<a id="m07d25"></a>

## 2026 年 7 月 25 日

## 今日進度：
### 影片：
1. [第1講 Vivado設計流程及使用模式](https://www.youtube.com/watch?v=9pylHMr0yfE&t=1s)
2. [How to use Vivado® Design Suite Part-5 Timing Summary Report](https://www.youtube.com/watch?v=zLs8P_PbAV4)
3. [63 - Vivado's Timing Reports](https://www.youtube.com/watch?v=Gdt5IBKGQos&t=254s)
4. [Xilinx Vivado Tutorial: Timing Analysis and Critical Path Optimization](https://www.youtube.com/watch?v=sc8LOViD0Jg&t=317s)

## 關鍵知識/詞彙：
### Vivado 完整流程概念
<img width="264" height="230" alt="image" src="https://github.com/user-attachments/assets/78066304-e249-4fa9-b87c-ba7c289a82c7" />

1. Simulation（模擬）
   * 主要作用： 執行 Behavioral Simulation（行為級模擬）。
   * 搭配你寫好的 Testbench 跑波形圖（Waveform）。在完全不需要連接任何硬體板子的情況下，先確認寫好的 Verilog/VHDL 邏輯功能是否正確。

2. RTL Analysis（RTL 分析 / 電路結構檢視）
   * 主要作用： 展開程式碼的 Schematic（電路原理圖） 與語法檢查。
   * 軟體會初步解析你的程式碼，把它畫成邏輯閘、暫存器（Flip-Flops）與多工器（Mux）組成的架構圖。你可以用它來確認： Vivado 解讀出的電路結構，是否跟自己所想像的一模一樣。
     
3. Synthesis（邏輯綜合）
   * 主要作用： 將文字程式碼轉換為門級網表（Gate-level Netlist）。
   * 軟體會把你寫的抽象邏輯（如 +、 -、 if-else），翻譯成 FPGA 晶片內部實際存在的底層單元，例如 LUT (Look-Up Table)、Flip-Flop (FF) 和 Block RAM。
     
4. Implementation（布局與布線 - Place & Route）
   * 主要作用： 將綜合後的電路實體化，並進行時序分析。
   * Placement (布局)： 決定把 Synthesis 產生的 LUT 和 FF 放到 FPGA 晶片上的哪個具體物理位置。
   * Routing (布線)： 將晶片內部的金屬導線接通。
   * Timing Analysis (時序分析)： 檢查訊號傳輸速度是否太慢、會不會產生 Setup/Hold Time 違規（Timing Violation）。

5. Program and Debug（燒錄與硬體除錯）
   * 主要作用： 生成燒錄檔、連線 FPGA 開發板與在線除錯。
   * Generate Bitstream： 將 Implementation 的結果打包成 .bit 燒錄檔。
   * Hardware Manager： 透過 USB 線連接開發板，把 .bit 檔燒進 FPGA 晶片。
   Logic Analyzer (ILA)： 當板子運作不正常時，可以在晶片內加入抓訊號的儀器，即時回傳晶片內部的波形到 Vivado 畫面上進行除錯。

6. 標準開發流程順序：
   * Simulation (先模擬) -> Synthesis (邏輯綜合) -> Implementation (布局布線) -> Program and Debug (產出 bit 檔並燒錄)

### XDC 檔（Xilinx Design Constraints）
1. 簡介
   * Vivado 的約束檔（Constraint File），副檔名為 .xdc。
   * XDC 檔就是指定「這個器官要連接到 FPGA 晶片的哪一個實體腳位」，以及「系統的時脈頻率是多少」。

2. XDC 檔最常見的兩大功能：
   * Pin Assignment（管腳約束 / 腳位綁定）：指定你的輸入輸出訊號對應到板子上的哪個按鈕或 LED 燈。
     ```verilog
     # 把 LED 訊號綁定到 FPGA 的 Y13 腳位，並設定電壓標準為 LVCMOS33
		set_property PACKAGE_PIN Y13 [get_ports {led}]
		set_property IOSTANDARD LVCMOS33 [get_ports {led}]
     ```
   * Clock Constraint（時脈約束）：告訴 Vivado 你的 Clock 頻率是多少（讓 Vivado 知道怎麼計算 WNS 報告）。
     ```verilog
     # 告訴 Vivado，sys_clk 這個腳位輸入的時脈週期是 10ns (也就是 100MHz)
		create_clock -period 10.000 -name sys_clk [get_ports sys_clk]
     ```
   
### Timing Report（時序報告）
<img width="756" height="125" alt="image" src="https://github.com/user-attachments/assets/b2da2c7b-28ca-4346-b51f-6256f45d8d5e" />

<img width="1358" height="725" alt="image" src="https://github.com/user-attachments/assets/18e836a5-0775-4527-a430-e66fdf442b1d" />


1. 簡介
   * 跑完 Implementation 後，Vivado 會幫你做全面嚴格的「時序檢查」。
   * 就像是電路的「體檢報告」。它告訴你：你的電路傳輸速度，能不能跟上你設定的 Clock（時脈）頻率？

2. 報告中最重要的地方
   * 最核心的就是查看電路有沒有 Timing Violation（時序違規），也就是訊號會不會「來不及跑完」。
   * 標準就是 Slack（時序裕量）：
     * Slack > 0（綠色）： 訊號傳輸時間綽綽有餘，電路可以在預期頻率下完美運作。
     * Slack < 0（紅色）： 訊號傳輸太慢了（Setup Time Violation）或太快了（Hold Time Violation），電路在實體晶片上會出錯（爆 Bug）。

3. WNS（Worst Negative Slack 最壞負裕量）
   * 定義： 全晶片所有路徑中，最嚴重的那條「延遲/卡頓」路徑缺了多少時間。
   * 重點評估：
     * 如果 WNS >= 0 ns：代表整張晶片的時序全部過關（Timing Met）。
     * 如果 WNS = -1.2 ns：代表最慢的那條路徑，超出了規定的時脈週期 1.2 ns，須優化程式碼或降低 Clock 頻率。

### Utilization 報告（資源使用率）
<img width="380" height="205" alt="image" src="https://github.com/user-attachments/assets/3470d57f-b3f7-48f5-b4ce-1e9914a2fe44" />

1. 定義： 你的程式碼佔用了這顆 FPGA 晶片百分之多少的硬體資源。
   
2. 重要性： 觀察晶片會不會「被塞爆」。如果 Utilization 超過 80% ~ 90%，Vivado 的 Implementation 會變得極度困難，甚至會導致時序爆發（WNS 變成負值）。
   
3. LUT / FF 用量

| 資源名稱 | 全名 | 核心功能與作用 |
| :--- | :--- | :--- |
| LUT | Look-Up Table (查找表) | 實現**組合邏輯（Combinational Logic）**。例如加法、減法、`if-else`、`case` 判斷。 |
| FF | Flip-Flop (觸發器/暫存器) | 實現**時序邏輯（Sequential Logic）**。用來儲存 1 bit 的資料，必須靠 Clock 驅動。 |

### 實際開發的連鎖反應
1. Timing Report、Utilization兩個報告要「一起看」
   * 如果 Utilization 報告顯示 LUT / FF 用量超過 80%~90%，晶片裡面會變得非常擁擠。Vivado 在做 Implementation時，被迫要把相連的邏輯放到距離很遠的地方，繞很長的金屬線。會導致訊號傳輸延遲大幅增加，最後在 Timing Report 裡跳出紅色的 WNS < 0（時序違規）。

[回目錄](#toc)

---

<a id="m07d27"></a>

## 2026 年 7 月 27 日

## 今日進度：
### 資料：
1. [Barrel Shifters in Verilog: A Beginner’s Guide to Fast Multi-Bit Shifting](https://medium.com/@ahe24mobile/barrel-shifters-in-verilog-a-beginners-guide-to-fast-multi-bit-shifting-121d1c5a2b62)
2. [How to Design an Efficient Barrel Shifter in Verilog: Step-by-Step Guide](https://vlsifacts.com/how-to-design-an-efficient-barrel-shifter-in-verilog-step-by-step-guide/)

## 今日成果探討：
### 32bit_ALU_V1（Baseline）- 設計初步 32-bit 構造、模型以及所支援的運算
<img width="544" height="316" alt="image" src="https://github.com/user-attachments/assets/edfdfcaf-8039-4a88-8e76-640d7a6a100d" />
<img width="923" height="507" alt="image" src="https://github.com/user-attachments/assets/24a57abe-c425-42a0-8ac1-af8253aafec1" />

### 8-bit Logical Left Barrel Shifter
* Design sources
```verilog
module Logical_Left_Barrel_Shifter(

    input [7:0]d_in,
    input [2:0]shamt,
    output [7:0]d_out
    
 );
    
    wire [7:0] t1, t2;
    
    // Shift by 1 bit if shamt第 0 位 == 1
    assign t1 = shamt[0] ? {d_in[6:0], 1'b0} : d_in;
    // Shift by 2 bit if shamt第 1 位 == 1
    assign t2 = shamt[1] ? {t1[5:0], 2'b00} : t1;
    // Shift by 4 bit if shamt第 2 位 == 1
    assign d_out = shamt[2] ? {t2[3:0], 4'b0000} : t2;
    
endmodule
```

* Simulation sources
```verilog
module barrel_shifter_tt();

reg [7:0]d_in;
reg [2:0]shamt;
wire [7:0]d_out;

Logical_Left_Barrel_Shifter tt(
    .d_in(d_in),
    .shamt(shamt),
    .d_out(d_out)
);

initial begin
    d_in = 8'b10110011; // Initialize input data 
    // Test all shift amounts from 0 to 7
    for(shamt=0; shamt<8; shamt=shamt+1)begin
        #10;// Wait 10 time units for output to stabilize
        $display("Time=%0t | shift_amt=%0d | data_in=%b | data_out=%b"
        ,$time, shamt, d_in, d_out);
    end
    #10;
    $finish;
end
```

* 模擬結果
<img width="536" height="377" alt="image" src="https://github.com/user-attachments/assets/3b93234d-1639-46c6-b798-0b28319c5f0f" />
<img width="512" height="159" alt="image" src="https://github.com/user-attachments/assets/1bba3fc9-40d6-4fe6-8058-f67cada8dd00" />



## 關鍵知識/詞彙：
### 邏輯移位／算數移位
1. 左移與右移的核心差別
   * 數學語意上的不同（乘法 vs 除法）：
     * 左移（Left Shift）： 位元向高位移動，數值上等同於乘以 2^n
     * 右移（Right Shift）： 位元向低位移動，數值上等同於除以 2^n（自動向下取整）

   * 補位規則的對稱性：
     * 左移（<< / <<<）： 補位行為完全對稱且一致，無論是邏輯還是算術，右側（LSB）空出來的位置一律補 0
     * 右移（>> / >>>）： 是算術與邏輯差異最顯著之處。邏輯右移左側永遠補 0；算術右移（且變數為 signed）左側會補最高有效位（MSB，即正數補 0、負數補 1），用以保持負數的數值正確性
  
   * 邊界溢位與精度損失：
     * 左移容易造成高位溢位（Overflow），若接收變數的位元寬度不夠，最左側的位元將會被丟棄
     * 右移則會造成低位精度的捨棄（Truncation），最右側移出的位元會直接丟失（相當於整數除法捨去餘數）。

2. 邏輯移位 vs 算術移位比較表

| 比較項目 | 邏輯移位 (Logical Shift) | 算術移位 (Arithmetic Shift) |
| :--- | :--- | :--- |
| **語法運算子** | `<<`（左移）、`>>`（右移） | `<<<`（左移）、`>>>`（右移） |
| **符號屬性 (Signedness)** | 強制作為 **Unsigned（無符號）** 處理 | 保留 **Signed（有符號）** 屬性<br>*(須宣告為 `signed` 變數)* |
| **左移補位行為** | 右側永遠**補 0** | 右側永遠**補 0**（與邏輯左移相同） |
| **右移補位行為** | 左側（MSB）永遠**補 0** | 若變數為 signed 則**補符號位 (MSB)**<br>若變數為 unsigned 則**補 0** |
| **位元擴展行為<br>(Sign Extension)** | 賦值給較長位元時，高位直接**補 0** | 賦值給較長位元時，依據符號位進行**符號擴展** |
| **主要應用場景** | 資料封包拆解、Mask 遮罩、純位元操作 | 有符號數的數學快速乘除法（2 的次方的乘除） |

### 桶型移位器 (Barrel Shifter) 
1. 簡介：是一種純組合邏輯電路，其最大特點為「可以在單一時脈週期內將資料向左或向右移動任意位數」

2. 運作原理：內部通常由多級 Multiplexer（MUX）對角線式連接而成。以 8-bit Barrel Shifter 為例，內部設計為 3 級 MUX：
   * 第 1 級決定是否移位 1 位 (2^0)
   * 第 2 級決定是否移位 2 位 (2^1)
   * 第 3 級決定是否移位 4 位 (2^2)
   * 藉由這些 2 的次方組合，即可在極短的組合邏輯延遲（O(\log N)）內完成 0~7 位的任意移位。

3. 適用情境：廣泛應用於現代 CPU 的 ALU（算術邏輯單元）與 DSP 中，用來支援單指令週期的位移操作。

### 一般移位暫存器 (Standard Shift Register)
1. 簡介：是一種時序邏輯電路，由多個 Flip-Flop（觸發器）串聯而成。

2. 運作原理：在每一個時脈邊緣（Clock Edge）到來時，資料會從前一級 Flip-Flop 傳遞到下一級，實現「每次 Clock 只移動 1 位元」的行為。
   * 優缺點： 雖然若要移位 N 位元需要花費 N 個時脈週期（吞吐量較低），但其電路結構非常簡潔、佔用晶片面積小，且沒有複雜的組合邏輯延遲問題。

3. 適用情境：適合用於串列通訊資料轉換（如 SPI、UART、I2C 的 SIPO / PISO 轉換）或暫存佇列（Shift Register FIFO）。

### Barrel Shifter vs 一般移位暫存器比較表

| 比較項目 | Barrel Shifter（桶型移位器） | 一般移位暫存器 (Standard Shift Register) |
| :--- | :--- | :--- |
| **核心架構** | 多級多工器（Multiplexer Array）組合邏輯 | 觸發器（D Flip-Flop）級聯串列時序電路 |
| **電路類型** | **純組合邏輯 (Combinational Logic)** | **時序邏輯 (Sequential Logic)** |
| **移位時間 (延遲)** | **1 個時脈週期內 (1 Clock Cycle)** 完成任意 $N$ 位元移位（延遲為 $O(\log N)$） | 需要 **$N$ 個時脈週期 (N Clock Cycles)** 才能移位 $N$ 位元（延遲為 $O(N)$） |
| **硬體資源 (面積)** | 較高，隨位元數成 $O(N \log N)$ 成長（大量 MUX） | 較低，隨位元數成 $O(N)$ 成長（僅需 DFF 與少許邏輯） |
| **關鍵路徑/延遲** | 組合邏輯線路較長（Gate Delay 較大），容易成為 Critical Path | 每個 Cycle 延遲極小（僅 DFF 的 $T_{co}$），易於達成高 Clock Frequency |
| **移位位數彈性** | 任意位數可單一週期直接指定（如直接移 5 位） | 逐位移位，移幾位就需要幾個 Clock 觸發 |
| **主要應用場景** | ALU、浮點數運算單元 (FPU)、DSP 算術運算、處理器指令集 (ARM Shifter) | 串列/並列轉換 (SIPO/PISO)、通訊介面 (SPI/UART)、資料緩衝佇列 |

* Trade-off when using Barrel Shifter：需要更多的邏輯電路（例如，a tree of multiplexers），從而換取更高的速度。當需要在一個週期內進行變速時，這種方法是值得的。

[回目錄](#toc)

---

<a id="m07d28"></a>

## 2026 年 7 月 28 日

## 今日進度：
### 資料：
1. [Verilog code for Arithmetic Logic Unit (ALU)](https://www.fpga4student.com/2017/06/Verilog-code-for-ALU.html)
2. [ALU design in Verilog using MIPS Instruction Set](https://electrobinary.blogspot.com/2021/02/alu-design-in-verilog-using-mips.html)

## 今日成果探討：
### ALU 設計：
### 32bit_ALU_V1（Baseline）- 完成 32-bit ALU baseline 版本與 debug 
* Design sources
```verilog
module alu_v1(
    input [31:0]a,
    input [31:0]b,
    input [2:0]op_code,
    output reg[31:0]res,
    output [3:0]flag
);
    //構建4個 32bit 暫存器用於 barrel shifter
    //Shamt 選用 b[4:0] 判斷移動幾個 bit
    reg [31:0]t1, t2, t3, t4;
    
    // 構建共用的 33-bit 加減法邏輯（在 case 外面算）
    wire sub;
    wire [31:0]b_op;
    wire [32:0]add_sub;
    wire carry;
    wire overflow;

    assign sub = (op_code == 3'b001);// op_code == 3'b001，執行減法
    assign b_op = b ^ {32{sub}}; // 將 b 逐位元反相
    assign add_sub = {1'b0, a} + {1'b0, b_op} + sub; // ADD: a+b；SUB: a + ~b + 1（2補數，+1 由 sub 提供）
    assign carry = add_sub[32]; //進位判斷 
    assign overflow = (~(a[31] ^ b_op[31])) && (a[31] ^ add_sub[31]);//溢位判斷

// 判斷 ALU 行為
always@(*)begin
    case(op_code)
        3'b000 : // a+b
            res = add_sub[31:0]; 
        3'b001 : // a-b 
            res = add_sub[31:0];
        3'b010 : 
            res = a & b;
        3'b011 : 
            res = a | b;
        3'b100 : 
            res = a ^ b;
        3'b101 : begin // 邏輯左移(<<)，缺項補0
            t1 = (b[0]) ? {a[30:0], 1'b0} : a;
            t2 = (b[1]) ? {t1[29:0], 2'b00} : t1;
            t3 = (b[2]) ? {t2[27:0], 4'b0000} : t2;
            t4 = (b[3]) ? {t3[23:0], 8'b00000000} : t3;
            res = (b[4]) ? {t4[15:0], 16'b00000000} : t4;
        end 
        3'b110 : begin // 算術右移(>>>)，補 signed bit a[31]
            t1 = (b[0]) ? {a[31], a[31:1]} : a;
            t2 = (b[1]) ? {{2{a[31]}}, t1[31:2]} : t1;
            t3 = (b[2]) ? {{4{a[31]}}, t2[31:4]} : t2;
            t4 = (b[3]) ? {{8{a[31]}}, t3[31:8]} : t3;
            res = (b[4]) ? {{16{a[31]}}, t4[31:16]} : t4; 
        end
        3'b111 : res = ($signed(a) < $signed(b)) ? 32'd1 : 32'd0; // 有號數比較
        default : res = 32'd0;
    endcase
end

// 構建 flag
wire a_s;
wire Z, N, C, V;

// flag 只在 ADD/SUB 時才有意義
assign a_s = (op_code == 3'b000) || (op_code == 3'b001);

assign Z = (res == 32'd0) ? 1 : 0; // 零旗標判斷
assign N = (res[31]) ? 1 : 0; // 負旗標判斷
assign C = (a_s) ? carry : 0; // 進位旗標判斷
assign V = (a_s) ? overflow : 0; // 溢位旗標判斷
    
assign flag = {Z, N, C, V}; // flag[3]=Z, flag[2]=N, flag[1]=C, flag[0]=V

endmodule
```

* Simulation sources
```verilog
module alu_v1_tt();

    reg [31:0]a, b;
    reg [2:0]op_code;
    wire [31:0]res;
    wire [3:0]flag;
    integer i;
    
    alu_v1 tt(
    .a(a),
    .b(b),
    .op_code(op_code),
    .res(res),
    .flag(flag)
    );
    
    initial begin
    $monitor("time=%0t op_code=%b a=%h b=%h res=%h flag=%b", $time, op_code, a, b, res, flag);
    a = 32'hF150A1B8;
    b = 32'h5F58258;
    for (i = 0; i < 8; i = i + 1) begin
        op_code = i[2:0];   // 對應 000~111
        #10;
    end
    $finish;   
    end   
endmodule
```

* 模擬結果
<img width="745" height="377" alt="image" src="https://github.com/user-attachments/assets/28336d72-38ed-4462-ac23-e0a8f90fb22c" />

## 遇到的困難與解決方案：
### 問題1：SLT 比較負數時判斷結果錯誤
* 原因：Verilog 的 wire/reg 預設是 unsigned，`a < b` 這種比較不會考慮 2 補數的符號位，導致負數被當成很大的正數去比大小
* 解法：用 `$signed()` 這個系統函式，把 `a`、`b` 重新解讀成有號數再比較
* 程式碼：
  ```verilog
	res = ($signed(a) < $signed(b)) ? 32'd1 : 32'd0;
  ```

### 問題2：一開始搞混了 signed() 跟 ~b+1 的用途，以為 a + $signed(b) 可以拿來做減法
* 原因：誤以為 `$signed()` 會「改變」訊號的數值
* 釐清後的觀念：
  * `$signed()` 是**重新解讀（reinterpretation）**：不會動任何一個 bit，只是告訴後面的運算子「把最高位當符號位去解讀」，本質上像加一個濾鏡去看同一份資料
  * `~b + 1` 是**數值轉換（value transformation）**：把每個 bit 反相再加 1，算出一個新的數值（2 補數的 -b）
  * 減法需要的是「真的把 b 變成 -b」，屬於數值轉換，`$signed()` 做不到這件事
* 另外發現：想共用加法器做減法、還要順便算 carry/overflow 時，要把 `a`、`b` 都多補一位變成 33-bit 再相加，「多留一個 bit 裝進位」的動作，`$signed()` 也做不到
* 程式碼：
  ```verilog
	// 構建共用的 33-bit 加減法邏輯（在 case 外面算）
    wire sub;
    wire [31:0]b_op;
    wire [32:0]add_sub;
    wire carry;
    wire overflow;

    assign sub = (op_code == 3'b001);// op_code == 3'b001，執行減法
    assign b_op = b ^ {32{sub}}; // 將 b 逐位元反相
    assign add_sub = {1'b0, a} + {1'b0, b_op} + sub; // ADD: a+b；SUB: a + ~b + 1（2補數，+1 由 sub 提供）
    assign carry = add_sub[32]; //進位判斷 
    assign overflow = (~(a[31] ^ b_op[31])) && (a[31] ^ add_sub[31]);//溢位判斷
  ```

## 關鍵知識/詞彙：
### Why Compute 33-bit Adder/Subtractor Outside the `always` Block?
#### 1. 資源共享與面積最佳化 (Resource Sharing)
* **傳統寫法問題**：若在 `always @(*)` 的 `case` 內分別寫 `res = a + b` 與 `res = a - b`，綜合工具 (Synthesizer) 容易推論出兩套獨立的 32-bit 加法器與減法器。
* **優化解法**：利用 2 補數原理 ($A + \sim B + 1$)，在外部僅需建置**一套通用加法器**搭配 XOR 邏輯門即可完成加/減法，顯著節省 FPGA LUT 資源與 ASIC 晶片面積。

#### 2. 精準擷取進位與溢位 (Carry & Overflow Detection)
* **位元擴充**：透過 33-bit `{1'b0, a} + {1'b0, b_op} + sub` 運算，防止加法溢出位元（Bit 32）在賦值給 32-bit 暫存器時被強制裁切（Truncate）。
* **訊號擷取**：
  * **Carry Flag ($C$)**：直接擷取最高位 `add_sub[32]`。
  * **Overflow Flag ($V$)**：利用符號位 `a[31]`, `b_op[31]`, `add_sub[31]` 精準推導有號數溢位。

#### 3. 數據通路與控制邏輯解耦 (Datapath & Control Decoupling)
* **Datapath (外部 `assign`)**：負責數據平行運算（加減法、邏輯運算、移位器同時計算）。
* **Control Logic (內部 `always`)**：`always` 區塊退化為**純粹的多路選擇器 (MUX)**，僅負責依 `op_code` 選取運算結果。
* **結構優點**：極大化降低控制邏輯複雜度，並防止在 `always` 邏輯分支不完備時誤推論出 Latch (鎖存器)。

#### 4. 預留 SLT (Set Less Than) 硬體共享路徑
* 在處理有號數比較（SLT）時，若寫 `$signed(a) < $signed(b)` 會額外合成一組比較器 (Comparator)。
* 將減法器放在外部後，SLT 即可直接複用減法器的運算結果與 Flags（$\text{Overflow} \oplus \text{Sign Bit}$），完全不需額外增加硬體運算單元。
---

### $signed()
* Verilog 系統函式，將訊號重新解讀為 2 補數表示的有號數，只改變「詮釋方式」，不改變原始 bit pattern
* 只在該次運算當下生效，不影響同一訊號在其他運算中的解讀方式

### Part Select（位元選取）
* 語法：訊號[高位:低位]，從一個多位元的訊號裡，取出連續一段 bit
* 範例：integer i 是 32-bit 有號數，i[2:0] 代表只取出 i 最低的 3 個 bit（第2、1、0位）
* 用途：當來源訊號位寬比目標訊號寬時，可以用 part select 明確指定要取哪幾位，讓程式碼意圖更清楚

```verilog
integer i;          // 32-bit
reg [2:0] op_code;   // 3-bit

op_code = i[2:0];    // 明確取 i 的最低 3 位給 op_code
```

* 補充：如果直接寫 op_code = i;（不加 part select），Verilog 會自動做**隱含截斷（implicit truncation）**——把較寬的訊號指派給較窄的訊號時，自動只取最低的幾個 bit、捨棄多出來的高位，結果跟 i[2:0] 完全一樣
* 那為什麼寫 i[2:0]：雖然結果一樣，但明寫出來能讓看程式碼的人清楚知道「這是刻意只取低位，不是漏寫」

### 相關語法：Part select 也能用在賦值的左邊
* 不只能「讀取」部分位元，也能只「賦值」給訊號的一部分，例如：
```verilog
reg [7:0] data;
data[3:0] = 4'b1010;   // 只改 data 的低 4 位，高 4 位不受影響
```

[回目錄](#toc)

---

<a id="m07d30"></a>

## 2026 年 7 月 30 日

## 今日進度：
### 刷題：複習 HDLBits 7/3 - 7/17 進度。
### 影片：
1. [A Practical Introduction to Edge AI](https://youtu.be/ibm6ZRi6Sm4?si=yXesCNbBqkw3CrrX)
2. [FPGA 是怎麼被發明的? 一口氣了解 Xilinx 跟 Altera 的 FPGA 爭霸史](https://www.youtube.com/watch?v=kRSLnkOKpPY)
3. [CACM September 2018 - A Domain Specific Architecture for Deep Neural Networks](https://www.youtube.com/watch?v=MbO_pIQLP34)
4. [A Practical Introduction to Edge AI](https://youtu.be/ibm6ZRi6Sm4?si=yXesCNbBqkw3CrrX)

## 關鍵知識/詞彙：
### DSA（Domain Specific Architecture，特定領域架構）
1. 定義：不追求「什麼都能做」的通用處理器（CPU），而是**針對特定任務**（例如矩陣運算、訊號處理、AI 推論）設計專用硬體電路，**犧牲通用性換取效能與能耗效率**。

2. 背景：
	* 摩爾定律放緩，單靠製程微縮已難以大幅提升效能
	* 通用 CPU 為了「什麼都能做」，硬體資源花在指令解碼、分支預測等通用邏輯上，效率不高
	* 特定應用（尤其是深度學習）的運算模式很固定（大量矩陣乘加），適合客製化硬體加速

3. 代表性例子：
	* Google TPU（針對深度學習矩陣運算設計）
	* GPU（針對平行運算優化，通用性介於 CPU 與 DSA 之間）
	* 各種 AI 加速器 IP（NPU）

4. 效能/彈性光譜：
	* CPU（通用）-> GPU（平行）-> DSA/ASIC（專用）
	* 客製化程度越高，效能/能耗比越好，但彈性越差、開發成本越高。

### Edge AI（邊緣運算 AI）
1. 定義：把 AI 推論（inference）放在終端裝置（手機、IoT 裝置、感測器）上執行，而不是把資料傳到雲端伺服器算完再傳回來。
   
2. 優點：
	* 延遲：**本地運算完成**，不需等待網路來回
	* 隱私：資料**不需上傳雲端**
	* 頻寬/成本：不需持續傳輸大量資料
	* 可靠性：**無網路連線**時仍可運作

3. 與 IC 設計的關聯：
	* Edge 裝置多為電池供電、體積受限，因此需要**低功耗、小面積**的 AI 加速器，而非雲端伺服器那種高功耗換高效能的做法
	* 邊緣裝置上的 AI 晶片，是 DSA 概念的實際應用之一：為推論任務特化，同時兼顧功耗與面積
	* 常見技術方向：
  		* 模型量化（以 INT8 甚至更低位元取代浮點運算，節省功耗與面積）
  		* 記憶體存取優化（AI 運算瓶頸常在資料搬移而非運算本身，因此有 In-memory computing 等討論方向）

[回目錄](#toc)

---

<a id="m07d31"></a>

## 2026 年 7 月 31 日

## 今日進度：
### 資料：
1. 複習 7/3 - 7/30 進度
2. [MIT 6.111 課程講義 Lecture 9《Pipelining & Verilog》(PDF)](https://web.mit.edu/6.111/www/f2016/handouts/L09.pdf)

## 關鍵知識/詞彙：
### Pipeline（管線化 / 流水線）
* 一種資料路徑設計技巧，把一段長的組合邏輯切成幾個較短的階段，中間插入暫存器，讓每個階段各自在一個 clock cycle 內完成
* 核心目的：**不是縮短單一筆資料的處理時間，而是提升整體吞吐量（throughput）**，因為每個階段變短了，可以用更高的 clock frequency 運作，而且每個 clock cycle 都能開始處理新的一筆資料

### Latency vs Throughput
* **Latency（延遲）**：一筆資料從輸入到輸出總共花的時間。切了 pipeline 之後，因為多了暫存器，latency 通常會「增加」
* **Throughput（吞吐量）**：單位時間內能處理完幾筆資料。切了 pipeline 之後，滿水位後可以每個 cycle 就出一筆結果，throughput 會明顯提升
* pipeline 設計的核心 **trade-off**：**犧牲一點 latency，換取大幅提升的 throughput**

### 為什麼切 Pipeline 能讓頻率變高
* 電路能跑多快，取決於整條電路裡最長的那條路徑（critical path）
* 例如一個 32-bit RCA 加法器的 critical path 是進位一路傳到最高位的延遲；如果從中間插一個暫存器切成兩段（低16/高16），critical path 就變成只需要走完「半段」的延遲，自然能撐更高的 clock frequency
* 換句話說：pipeline 是用「空間換時間」——多花面積（暫存器）去換取更短的每級延遲

### Balanced Pipeline（平衡管線）
* 切 pipeline 時，如果某條路徑（例如邏輯運算）本身延遲很短，也要跟著切同樣深度的暫存器級數，確保所有分支的資料在「同一拍」到齊
* 常見的錯誤：只把最長的那條路徑（如加法器）切了暫存器，其他較短的路徑忘記跟著切，導致 MUX 選出來的資料其實不是同一時間點的結果，造成功能錯誤

### Pipeline 在單顆 ALU（無資料相依）跟 CPU pipeline 的差別
* 單獨一顆 ALU 電路本身是無狀態（stateless）的組合功能單元，插入 pipeline 不會有 data hazard 問題
* CPU 的五級 pipeline（IF/ID/EX/MEM/WB）裡，hazard 問題來自「指令之間」的相依性（例如下一條指令要用到上一條還沒算完的結果），跟切 ALU 內部的 pipeline 是完全不同層次的問題

[回目錄](#toc)

---

<a id="m08d01"></a>

## 2026 年 8 月 1 日

## 今日成果探討：
### ALU 設計：
### 32bit_ALU_V1（Baseline） - 改寫 32-bit ALU baseline 版本 testbench
* 這次測試設計採用 corner case（邊界案例）驗證思路，針對電路裡最容易出錯的幾個地方各自設計專門的測資，而不是隨機測試。
* golden value（預期結果）全部自己手動用二進位/2補數算過，沒有拿 RTL 邏輯反推，避免用同一套可能有 bug 的邏輯驗證自己。

1. ADD / SUB 基本功能
```verilog
check(32'h0000_00F0, 32'h0000_000F, 3'b000, 32'h0000_00FF, 0,0,0,0); // ADD
check(32'h0000_00F0, 32'h0000_000F, 3'b001, 32'h0000_00E1, 0,0,1,0); // SUB
```
* 用意：先確認共用的 33-bit 加減法邏輯（`add_sub`）在正常數值下功能正確，這是後面所有 flag 判斷的基礎，要先確保這塊沒問題
* SUB 那組刻意讓 `a > b`，驗證正常減法沒有借位時 carry 應該是 1（`C=1`）

2. AND / OR / XOR 邏輯運算覆蓋率
```verilog
check(32'hFF00_FF00, 32'h0F0F_0F0F, 3'b010, 32'h0F00_0F00, 0,0,0,0); // AND
check(32'hFF00_FF00, 32'h0F0F_0F0F, 3'b011, 32'hFF0F_FF0F, 0,1,0,0); // OR
check(32'hFF00_FF00, 32'h0F0F_0F0F, 3'b100, 32'hF00F_F00F, 0,1,0,0); // XOR
```
* 用意：一開始這 3 個運算完全沒被測到，屬於覆蓋率破洞，補上確保 8 個 opcode 全部至少測過一次
* 選用 `FF00FF00` / `0F0F0F0F` 這種棋盤式 bit pattern，方便手動驗算每個 bit 的邏輯結果，也能同時檢查出每組結果的正負號（N flag）算得對不對

3. SRA 符號延伸（sign extension）
```verilog
check(32'hF123_4567, 32'h0000_0004, 3'b110, 32'hFF12_3456, 0,1,0,0); // SRA
```
* 用意：驗證算術右移補的是「符號位」而不是固定補 0。刻意選 `a` 最高位是 1（負數）的數值，因為如果 `a` 是正數，SRA 補符號位跟 SRL 補0結果會一樣，根本測不出補位邏輯有沒有寫對
* `shamt = b[4:0] = 4`，也順便驗證了移位量不是固定值、而是真的照 `b` 的低5位在算

4. ADD Overflow 邊界
```verilog
check(32'h7FFF_FFFF, 32'h0000_0001, 3'b000, 32'h8000_0000, 0,1,0,1); // ADD overflow
```
* 用意：`0x7FFFFFFF` 是 32-bit 有號數能表示的最大正數，加 1 之後理論上會變成 `0x80000000`（有號數解讀下是最負的數），這是刻意設計來觸發 overflow 的邊界案例
* 專門驗證 overflow 判斷式 `(~(a^b_op)) && (a^add_sub)`（兩運算元同號、結果卻異號）有沒有正確抓到這種情況，一般隨便挑的數值很難自然踩到這個邊界

5. SLT 有號數比較
```verilog
check(32'hFFFF_FFFF, 32'h0000_0005, 3'b111, 32'h0000_0001, 0,0,0,0); // SLT
```
* 用意：`0xFFFFFFFF` 當 unsigned 看是一個很大的正數，當 signed 看則是 -1。這組刻意用這個數值，就是要驗證 `$signed(a) < $signed(b)` 有沒有真的把它當成負數處理
* 如果沒加 `$signed`，這組測試會判斷成「4294967295 < 5 為假」，跟正確答案（-1 < 5 為真）相反，是專門抓「忘記處理 signed」這種 bug 的案例

6. Shamt 邊界值（0 與 31）
```verilog
check(32'h0000_0001, 32'h0000_0000, 3'b101, 32'h0000_0001, 0,0,0,0); // shamt=0
check(32'h0000_0001, 32'h0000_001F, 3'b101, 32'h8000_0000, 0,1,0,0); // shamt=31
```
* 用意：移位量的合法範圍是 0~31，這是兩端的極值，最容易被忽略（很多人只測中間值）
* `shamt=0`：驗證「不移位」的情況下，barrel shifter 每一級的 mux 都要正確選到「不動」那個分支，結果應該跟輸入完全一樣
* `shamt=31`：驗證移到底的情況，5 級 mux 全部要選到「移」的那個分支，結果應該只剩最低位的 1 被推到最高位

* Simulation sources
```verilog
module alu_v1_tt();

    reg [31:0]a, b;
    reg [2:0]op_code;
    wire [31:0]res;
    wire [3:0]flag;
    integer i;
    
    integer error_count; // 用於計算"error"次數
    integer test_count; // 用於計算"test"次數
    
    alu_v1 tt(
    .a(a),
    .b(b),
    .op_code(op_code),
    .res(res),
    .flag(flag)
    );
    
    task automatic check(
        input [31:0]t_a, // a的測試變數
        input [31:0]t_b, // b的測試變數
        input [2:0]t_op, // op_code的測試變數
        input [31:0]t_res, // res的測試變數
        input t_z, t_n, t_c, t_v // flag的測試變數
    );
        begin
            a = t_a; b = t_b; op_code = t_op;
            #10;
            test_count = test_count + 1; // 每次開始測試 test_count 次數 +1
            if(res !== t_res || flag !== {t_z, t_n, t_c, t_v})begin // res 結果或 flag 結果不符
                error_count = error_count + 1; // 錯誤就把 error_count 次數 +1
                $display("[FAIL]：%0d, op_code = %b, a = %h, b = %h | got res = %h, flag = %b | t_res = %h, flag = %b",
                test_count, t_op, t_a, t_b, res, flag, t_res, {t_z, t_n, t_c, t_v});
            end
            else begin
                $display("[PASS]：%0d, op_code = %b", test_count, t_op);
            end
        end
    endtask
    
    initial begin
        error_count = 0;
        test_count = 0;
        
        // 基本功能：ADD / SUB 
        check(32'h0000_00F0, 32'h0000_000F, 3'b000, 32'h0000_00FF, 0,0,0,0); // ADD
        check(32'h0000_00F0, 32'h0000_000F, 3'b001, 32'h0000_00E1, 0,0,1,0); // SUB
        
        // 邏輯運算：AND / OR / XOR
        check(32'hFF00_FF00, 32'h0F0F_0F0F, 3'b010, 32'h0F00_0F00, 0,0,0,0); // AND
        check(32'hFF00_FF00, 32'h0F0F_0F0F, 3'b011, 32'hFF0F_FF0F, 0,1,0,0); // OR
        check(32'hFF00_FF00, 32'h0F0F_0F0F, 3'b100, 32'hF00F_F00F, 0,1,0,0); // XOR
        
        // 針對電路容易出錯的地方各自設計測資
        check(32'hF123_4567, 32'h0000_0004, 3'b110, 32'hFF12_3456, 0,1,0,0); // SRA 符號延伸
        check(32'h7FFF_FFFF, 32'h0000_0001, 3'b000, 32'h8000_0000, 0,1,0,1); // ADD overflow
        check(32'hFFFF_FFFF, 32'h0000_0005, 3'b111, 32'h0000_0001, 0,0,0,0); // SLT：-1 < 5
        check(32'h0000_0001, 32'h0000_0000, 3'b101, 32'h0000_0001, 0,0,0,0); // shamt=0
        check(32'h0000_0001, 32'h0000_001F, 3'b101, 32'h8000_0000, 0,1,0,0); // shamt=31
        
        $display("\n測試完成：共 %0d 組，失敗 %0d 組", test_count, error_count);
        if(error_count == 0)begin
            $display("ALL TESTS PASSED");
        end
        $finish;       
    end  
endmodule
```

* 模擬結果
<img width="214" height="251" alt="image" src="https://github.com/user-attachments/assets/806079cd-4cc0-4a13-b4b7-5297b3a1180a" />

## 遇到的困難與解決方案：
### 問題：跑 alu_tt 模擬沒有跑出結果
* 原因：task 內少寫 `#10`，比對時機在 DUT 組合邏輯還沒重新算完前就執行，導致比對到殘留的舊值（race condition）
* 解法：修法是每次改完輸入後一定要留一段延遲再比對

## 關鍵知識/詞彙：
### task
* 用來把一段重複會用到的程序邏輯包裝起來的語法，概念類似其他語言的"函式（function）"，但更專門用於 procedural/testbench 情境
* 語法結構：
```verilog
task automatic 任務名稱(
    input  型別 參數1,
    input  型別 參數2,
    output 型別 參數3   // 也可以有輸出參數
);
    begin
        // 任務內容
    end
endtask
```
* 呼叫方式跟函式一樣：`任務名稱(引數1, 引數2, ...);`

### task vs function 的差別
* `function` 一定要回傳一個值（像數學函式 y=f(x)），且**不能用延遲語法（#10 這種）**
* `task` 不用回傳值，**可以在裡面使用延遲語法**，因為驗證流程常需要「設定輸入 -> 等待一段時間 -> 再比對結果」，所以 testbench 裡通常用 task 而不是 function

### automatic 關鍵字
* 代表這個 task 每次被呼叫時，會重新配置一份獨立的變數空間（可重入 re-entrant）
* 如果不加（預設是 static），task 裡的變數是全域共用同一份，多處同時呼叫同一個 task 時容易互相干擾出錯
* 寫 testbench 時養成習慣加 automatic 比較保險

### task 裡的 input 跟 module port 的 input 不是同一件事
* module 的 input 是硬體接腳
* task 的 input 是「呼叫這個 task 時要傳進來的參數」，性質比較接近程式語言裡函式的參數列表

### task / function 參數為什麼不用寫 reg
* module 的 port 跟 task/function 的參數，是兩套不同的規則：
  * module 的 port 是在描述「電路怎麼接」：input 預設是 wire（外部持續驅動），output 若要在 always/case 裡程序式賦值，必須額外宣告成 reg
  * task/function 的參數本質上是「呼叫時把值複製一份進來、用完就結束」，比較像程式語言裡函式的區域變數，不涉及電路接線的概念
* 因為 task/function 是 procedural（程序式）區塊，Verilog 語法規則直接讓它的 input/output/inout 參數天生具備變數（reg-like）性質，不需要另外寫 reg 宣告

### 呼叫 task 時是「傳值」，不是「型別繼承」
* task 的參數型別（變數）是宣告時就固定的，不會因為呼叫者傳進來的是 wire、reg 還是常數而改變
* 呼叫當下，Verilog 做的是把呼叫者傳進來的「值」複製一份到 task 內部的參數變數裡（類似傳值 pass-by-value），型別本身完全不受呼叫者影響
* 如果傳進去的值位寬跟參數宣告的不一樣，Verilog 會照一般賦值規則自動調整位寬（不夠補0、多的截斷），這跟型別是否為 reg 是兩件獨立的事，位寬調整的規則與 part select 提過的隱含截斷是同一套

### 實際應用：把重複的測試流程包成一個 check task
* 把「設定輸入 -> 等待 -> 比對結果 -> 印出 PASS/FAIL」這套固定流程包成一個 task，之後每測一組資料只要呼叫一次 `check(...)`，不用每次都手動複製貼上重複的程式碼

[回目錄](#toc)

---

<a id="m08d02"></a>

## 2026 年 8 月 2 日

## 今日成果探討：
### ALU 設計：
### 32bit_ALU_V1（Baseline） - 第一次 Synthesis + Implementation 結果，並記錄收斂到 WNS 接近 0 的結果
* Constraints sources - 1st
```
create_clock -period 20 -name clk [get_ports clk]
```

* Constraints sources - 2nd
```
create_clock -period 8 -name clk [get_ports clk]
```

* Constraints sources - 3rd
```
create_clock -period 7.2 -name clk [get_ports clk]
```

* Design sources（wrapper）
```verilog
module alu_v1_wrapper(
    input clk,
    input [31:0]a_in,
    input [31:0]b_in,
    input [2:0]op_in,
    output reg [31:0]res_out,
    output reg  [3:0]flag_out
);
    
    reg [31:0] a_r; // 鎖住輸入的暫存器，posedge clk 時取樣 a_in/b_in
    reg [31:0] b_r;
    reg [2:0] op_r; // 鎖住輸入的暫存器，posedge clk 時取樣 op_in
    wire [31:0] res_w; // alu_v1 算出的組合邏輯結果（尚未鎖存）
    wire [3:0] flag_w; // alu_v1 算出的組合邏輯 flag（尚未鎖存）
    
    always@(posedge clk)begin
        /*
        輸入暫存器：把當下的 a_in/b_in/op_in 取樣鎖住，讓 alu_v1 core 拿到的是穩定值
        ，而不是隨時可能變動的外部輸入
        */
        a_r <= a_in; 
        b_r <= b_in;
        op_r <= op_in;
        // 輸出暫存器：把 alu_v1 算好的組合邏輯結果取樣鎖住，才能輸出穩定的 res_out/flag_out
        res_out <= res_w;
        flag_out <= flag_w;
    end
    
    // alu_v1：純組合邏輯核心，接的是已經被鎖住的 a_r/b_r/op_r（不是原始輸入a_in、b_in、op_in）
    alu_v1 core(
    .a(a_r),
    .b(b_r),
    .op_code(op_r),
    .res(res_w),
    .flag(flag_w) 
    );

endmodule
```

* 模擬結果
1. period 20：
   * 反推 Fmax：`(20 - 10.789) = 9.211ns -> Fmax ≈ 1000 / 9.211 ≈ 108.6MHz`
<img width="1327" height="91" alt="image" src="https://github.com/user-attachments/assets/5a9e0bad-958f-477c-8a87-4f3f2e02cb07" />

2. period 8：
   * 反推 Fmax：`(8 − 0.970) = 7.030ns -> Fmax ≈ 1000 / 7.030 ≈ 142.2 MHz`
<img width="1326" height="88" alt="image" src="https://github.com/user-attachments/assets/abf51b0f-e8e4-490c-9b74-2e08b15c379e" />

3. period 7.2：
   * 反推 Fmax：`(7.2 − 0.516) = 6.684ns -> Fmax ≈ 1000 / 6.684 ≈ 149.6 MHz`
<img width="1327" height="99" alt="image" src="https://github.com/user-attachments/assets/a5696367-fd6b-4b48-9b5b-79145aaacbf5" />

### ALU_V1（Baseline）最終基準線數據
* Period = 7.2 ns, WNS = 0.516 ns
* Fmax ≈ 149.6 MHz
* LUT = 327, FF = 103

### ALU_V2（pipeline） - pipeline ALU 設計規劃
1. 在 alu_v1 中的 critical path
   * Barrel Shifter（桶型移位器）：最主要的 Critical Path
     * 邏輯結構： 採用 5 階串聯的條件選擇器（`b[0]` ~ `b[4]` 對應 1, 2, 4, 8, 16 bits 移位）。
	 * 延遲原因： 訊號必須**連續穿過 5 個 32-bit MUX**。每一個 MUX 的 Gate Delay 會**線性累加**，形成全模組最長的邏輯鏈（Logic Chain）。

   * 33-bit Add/Sub（加減法器）：次要瓶頸
	 * 邏輯結構： `assign add_sub = {1'b0, a} + {1 me0, b_op} + sub;`
	 * 延遲原因： 高位元（MSB）必須等待低位元（LSB）一路傳遞上來的**進位訊號（Carry Chain）**，需等待 32 個 Full Adder 的傳遞延遲。

   * 位元邏輯運算（AND / OR / XOR）：非瓶頸
	 * 邏輯結構： 32-bit 平行運算。
	 * 延遲原因： 僅需經過 **1 階邏輯門**，無位元間的依賴關係，延遲極短。

2. 流水線（Pipelining）切割策略
   * 為什麼不採用 16-bit / 16-bit 高低位拆分？
   	 * **加法器 Carry 依賴：** 高 16-bit 必須等待低 16-bit 的 Carry Out，橫向拆分無法打破時間依賴。
     * **移位器位元跨界：** 桶型移位器的資料會在 32-bit 空間內跨界移動，拆成高低 16-bit 會破壞移位邏輯。

   * 2-Stage Pipeline 切割方案 (縱向階段切割)
     * Stage 1：Shifter 前 3 階 (b[0]~b[2]: 1, 2, 4 bits 移位) ； 33-bit 加減法運算 (ADD / SUB / SLT 準備)
     * Stage 2：Shifter 後 2 階 (b[3]~b[4]: 8, 16 bits 移位)；SLT 邏輯與 Flag 生成 (Z, N, C, V)

   * 2-Stage Pipeline 切割方案原因
     * 時間延遲的「均等平分」（Timing Balance）
       * 桶型移位器總共有 5 階 MUX 選擇器
       * Stage 1 切前 3 階（1, 2, 4 bits）： 穿過 3 個 MUX。
       * Stage 2 切後 2 階（8, 16 bits）： 穿過 2 個 MUX ＋ 1 個最終輸出的 MUX（多路選擇 case）。
       * 讓 Stage 1 與 Stage 2 的邏輯門延遲（Gate Delay）平分
    
	 * 邏輯跨度與加法器同步
      * 加法器的延遲： 32-bit 的進位鏈（Carry Chain）傳播時間，大約剛好等於 2 ~ 3 個 MUX 的延遲。
      * 在 Stage 1：當移位器做完前 3 階（1, 2, 4 bits）時，33-bit 加法器也剛好算完！
      * 兩大運算單元可以在同一個時脈邊緣（Clock Edge） 一起將結果鎖進 Stage 1 暫存器。
    
	* 簡化 Stage 2 的 SLT 與 Flag 計算
	  * 因為加法器在 Stage 1 已經算完了 add_sub
      * Stage 2 就可以直接利用 Stage 1 留下來的 add / sub 結果來判斷溢位（Overflow）與產生 Flag，不會擠壓到 Stage 2 的時序。  

## 遇到的困難與解決方案：
### 問題：
### 為什麼純組合邏輯的 ALU 需要包一層 wrapper 才能做 STA
* `alu_v1` 沒有 clk，無法建立合法的「暫存器→暫存器」timing path
* Wrapper 額外做輸入暫存器（鎖住 a_in/b_in/op_in）與輸出暫存器（鎖住 res/flag），中間接純組合邏輯的 alu_v1，形成合法同步結構
* alu_v1 core 接的是已鎖存的 a_r/b_r/op_r，不是原始輸入 a_in/b_in/op_in，確保組合邏輯的輸入來源穩定，才能被 STA 正確分析
* clk 需要同時接到輸入暫存器與輸出暫存器兩邊

## 關鍵知識/詞彙：
### Synthesis/STA 路徑 vs 功能模擬路徑
* STA：RTL + XDC → Synthesis/Implementation → Timing Report（WNS/Fmax），input 只是被當成晶片接腳，不需要任何東西驅動，也不需要 testbench
* 模擬：RTL + Testbench（用 reg 主動驅動 input）→ Simulator → 波形/PASS-FAIL，目的是驗證邏輯對不對
* 兩條路徑完全獨立，互不需要

### WNS 與 Fmax 的關係
* Timing Report 不會直接列出 Fmax，只給 WNS，需要自己反推

### FPGA 底層架構：桶型移位器 vs. 加法器延遲觀念
1. 桶型移位器（Barrel Shifter）的延遲觀念
* 底層實現機制： 採用 FPGA 內部的 LUT（Look-Up Table, 查找表） 來實現多路選擇器（MUX）。
* 延遲特性：
	* 串聯加成 (Cascaded)： 32-bit 桶型移位器需要做 5 階判斷（1, 2, 4, 8, 16 bits），等於資料必須連續穿過 5 個 MUX。
 	* 佈線開銷 (Routing Delay)： 每次經過一個 MUX，資料都要走出 LUT、經過 FPGA 的通用內部連線，再進入下一個 MUX。

2. 加法器（32-bit Adder）的延遲觀念
* 底層實現機制： 使用 FPGA 晶片內部硬體預先刻好的「專用高速進位鏈」（Dedicated Carry Chain，如 CARRY4 / CARRY8 模組）。
* 延遲特性：
	* 免走通用佈線： 進位訊號（Carry bit）從 Bit 0 傳到 Bit 31 時，使用的是硬體矽晶圓上專屬的硬化線路，不佔用通用的 LUT 佈線資源。
	* 傳播速度極快： 專用進位鏈傳遞 1 bit 的延遲非常小（僅數十皮秒, picoseconds）。

3. 以常見的 FPGA 製程（如 Xilinx 7-Series）為例，兩者的邏輯延遲量級比較

| 比較項目 | 桶型移位器 (Barrel Shifter) | 32-bit 加法器 (Adder) |
| --- | --- | --- |
| **底層硬體資源** | 通用 LUT (Look-Up Table) + 通用連線 | **專用硬體進位鏈 (Dedicated Carry Chain)** |
| **訊號傳遞路徑** | 5 階 MUX 串聯鏈 (Cascade Chain) | 1 階 LUT 輸入 + 32-bit 硬體進位傳遞 |
| **實體佈線開銷** | 高 (每次跨 MUX 皆需走通用佈線) | 低 (走晶片預先刻好的專用高速通道) |
| **估算延遲時間** | 約 **2.0 ~ 2.5 ns** *(最慢)* | 約 **1.0 ~ 1.2 ns** |
| **相對延遲比例** | **100% (基準 Critical Path)** | **約為移位器的 50% (相當於 2~3 個 MUX)** |

[回目錄](#toc)

---

<a id="m08d03"></a>

## 2026 年 8 月 3 日

## 今日成果探討：
### ALU_V2（pipeline）設計：完成 RTL，共歷經 5 輪修正才達到邏輯正確
* Design sources
```verilog
module alu_v2(
    input clk,
    input rst_n,
    input [31:0]a,
    input [31:0]b,
    input [2:0]op_code,
    output reg[31:0]res,
    output reg[3:0]flag
);

// --- stag1：前半段運算　＋　暫存器（stag1 registers）---

    //構建3個 32bit 暫存器用於 barrel shifter
    //Shamt 選用 b[0] ~ b[2] 判斷移動幾個 bit
    wire [31:0]s1_l, s2_l, s3_l; 
    wire [31:0]s1_r, s2_r, s3_r;
    
    // 構建共用的 33-bit 加減法邏輯（在 case 外面算）
    wire sub;
    wire [31:0]b_op;
    wire [32:0]add_sub;

    assign sub = (op_code == 3'b001); // op_code == 3'b001，執行減法
    assign b_op = b ^ {32{sub}}; // 將 b 逐位元反相
    assign add_sub = {1'b0, a} + {1'b0, b_op} + sub; // ADD: a+b；SUB: a + ~b + 1（2補數，+1 由 sub 提供）
    
    // b[0] ~ b[2] 的 logic_shift_left
    assign s1_l = (b[0]) ? {a[30:0], 1'b0} : a;
    assign s2_l = (b[1]) ? {s1_l[29:0], 2'b00} : s1_l;
    assign s3_l = (b[2]) ? {s2_l[27:0], 4'b0000} : s2_l;
    
    // b[0] ~ b[2] 的 arithmetic_shift_right
    assign s1_r = (b[0]) ? {a[31], a[31:1]} : a;
    assign s2_r = (b[1]) ? {{2{a[31]}}, s1_r[31:2]} : s1_r;
    assign s3_r = (b[2]) ? {{4{a[31]}}, s2_r[31:4]} : s2_r;
    
    // 構建 stage1 -> stage2 中間暫存器
    reg [31:0]a_stg1, b_stg1;
    reg [2:0]op_code_stg1;
    reg [32:0]add_sub_stg1;
    reg [31:0]b_op_stg1;
    reg [31:0]shift_stg_l;
    reg [31:0]shift_stg_r;
    reg [31:0]res_stg1;
    
// 前半段資料 -> stage 1
always@(posedge clk)begin
    if(~rst_n)begin
        a_stg1 <= 0;
        b_stg1 <= 0;
        b_op_stg1 <= 0;
        op_code_stg1 <= 0;
        add_sub_stg1 <= 0;
        shift_stg_l <= 0;
        shift_stg_r <= 0;
        res_stg1 <= 0;
    end
    else begin
        a_stg1 <= a;
        b_stg1 <= b;
        b_op_stg1 <= b_op;
        op_code_stg1 <= op_code;
        
        // Stage 1 行為
        case(op_code)
            3'b000 : add_sub_stg1 <= add_sub; // +、- 法運算結果存儲
            3'b001 : add_sub_stg1 <= add_sub; // +、- 法運算結果存儲
            3'b010 : res_stg1 <= a & b;
            3'b011 : res_stg1 <= a | b;
            3'b100 : res_stg1 <= a ^ b;
            3'b101 : shift_stg_l <= s3_l; // b[0] ~ b[3] 移位結果存儲
            3'b110 : shift_stg_r <= s3_r; // b[0] ~ b[3] 移位結果存儲
            3'b111 : res_stg1 <= ($signed(a) < $signed(b)) ? 32'd1 : 32'd0;
            default : res_stg1 <= 0;
        endcase      
    end   
end
// --- stag1：前半段運算　＋　暫存器（stag1 registers）結束---

// --- stag2：後半段運算　＋　暫存器（stag2 registers）---
    
    //構建2個 32bit 暫存器用於 barrel shifter
    //Shamt 選用 b_stg1[3] ~ b_stg1[4] 判斷移動幾個 bit
    wire [31:0]s4_l, shift_l_res;
    wire [31:0]s4_r, shift_r_res;
    
    // b_stg1[3] ~ b_stg1[4] 的 logic_shift_left
    assign s4_l = (b_stg1[3]) ? {shift_stg_l[23:0], 8'b00000000} : shift_stg_l;
    assign shift_l_res = (b_stg1[4]) ? {s4_l[15:0], 16'b0000000000000000} : s4_l;
    // b_stg1[3] ~ b_stg1[4] 的 arithmetic_shift_right
    assign s4_r = (b_stg1[3]) ? {{8{a_stg1[31]}}, shift_stg_r[31:8]} : shift_stg_r;
    assign shift_r_res = (b_stg1[4]) ? {{16{a_stg1[31]}}, s4_r[31:16]} : s4_r;
    
    // 構建進位與溢位判斷
    wire carry_stg1;
    wire overflow_stg1;
    assign carry_stg1 = add_sub_stg1[32]; //進位判斷 
    assign overflow_stg1 = (~(a_stg1[31] ^ b_op_stg1[31])) && (a_stg1[31] ^ add_sub_stg1[31]); //溢位判斷
    
    // stage 1 -> stage 2（final_res）
    reg [31:0] final_res;
    always @(*) begin
        case(op_code_stg1)
            3'b000 : final_res = add_sub_stg1[31:0];
            3'b001 : final_res = add_sub_stg1[31:0];
            3'b010 : final_res = res_stg1;
            3'b011 : final_res = res_stg1;
            3'b100 : final_res = res_stg1;
            3'b101: final_res = shift_l_res;
            3'b110: final_res = shift_r_res;
            3'b111 : final_res = res_stg1;
            default: final_res = 0;
        endcase
    end
    
// stage 2 -> resault
always@(posedge clk)begin
    if(~rst_n)begin
        res <= 0;
        flag <= 0;
    end
    else begin
        res <= final_res; // 直接用統一選好的值，case 不用重複寫兩次
        // Z/N 對每種運算都更新，C/V 只在 ADD/SUB 才有意義
        flag <= {(final_res == 32'd0), final_res[31],
         ((op_code_stg1==3'b000)||(op_code_stg1==3'b001)) ? carry_stg1    : 1'b0,
         ((op_code_stg1==3'b000)||(op_code_stg1==3'b001)) ? overflow_stg1 : 1'b0};
    end   
end
// --- stag2：後半段運算　＋　暫存器（stag2 registers）結束---   
endmodule
```

## 遇到的困難與解決方案：
### 問題1：Stage1/Stage2 之間資料流沒有真的接起來
* 原因：Stage2 算移位結果時，用的是原始未鎖存的 `b`、`s3_l`、`s3_r`，跟 Stage1 鎖存的 `op_code_stg1`（已延遲一拍）時間點對不上，等於移位運算完全沒被 pipeline 到
* 解法：Stage1 額外做 `shift_stg_l`/`shift_stg_r` 兩個暫存器，把中間移位結果鎖存起來，Stage2 改用鎖存後的值繼續算

### 問題2：case/if 判斷式寫在 always block 的 if(reset)/else 外面，導致 reset 沒有真正生效
* 原因：同一個訊號在 reset 分支跟外層又被賦值一次，最後執行到的那次才生效，蓋掉 reset 設定的值
* 解法：把 case/if 都搬進對應的 else begin...end 裡面

### 問題3：flag 讀到「舊」的 Z/N/C/V 中繼暫存器（非阻塞賦值特性）
* 原因：`<=` 賦值右邊讀到的是這次賦值前的舊值，`flag <= {Z,N,C,V}` 會慢一拍
* 解法：改成直接用當下算出的訊號組合，不繞經中繼暫存器

### 問題4：Stage2 移位控制訊號（b[3] / b[4]）用的仍是原始未鎖存的 b
* 原因：`shift_stg_l`/`shift_stg_r` 是上一拍鎖存的資料，但判斷要不要繼續移的 `b[3]`/`b[4]` 卻是這一拍當下最新的 b，資料跟控制時間點不一致
* 解法：改成 `b_stg1[3]`/`b_stg1[4]`

### 問題5：sub_stg1 沒有被鎖存，b_op_stg1 用當下的 sub 去配鎖存過的 b_stg1
* 原因：控制訊號跟資料時間點不一致，跟問題5是同一類問題
* 解法：Stage1 額外鎖存 `sub_stg1`，Stage2 改用 `b_op_stg1 = b_stg1 ^ {32{sub_stg1}}`

### 問題6：ADD / SUB 的 flag 讀錯來源（反覆出現在第1、2版，第3版才真正解決）
* 原因：ADD/SUB 的真正結果存在 `add_sub_stg1`，但 flag 判斷 Z/N 時卻讀取 `res_stg1`（該次 case 沒有對應分支，值是殘留的舊值），導致 ADD/SUB 的 Z/N flag 完全錯誤
* 解法：在 Stage2 用組合邏輯統一算出 `final_res`（依 op_code_stg1 選出這一拍真正的最終結果，ADD/SUB 選 add_sub_stg1，其餘選對應暫存器），res 跟 flag 的 Z/N 都從 final_res 取值，不再各自各的

### 問題7：flag 只有 ADD / SUB 才更新，其他運算 flag 維持舊值不動
* 原因：整個 flag（含 Z/N）都包在 `if(ADD||SUB)` 裡面才更新，跟 baseline 行為（Z/N 每種運算都要算，只有 C/V 限定 ADD/SUB）不一致
* 解法：拿掉 Z/N 的 if 限制，改成永遠算 Z/N，只有 C/V 用三元運算子限定 ADD/SUB 才給實際值、否則補 0

## 關鍵知識/詞彙：
### Pipeline 設計中「控制訊號要跟資料同一拍」的原則
* 切 pipeline 時，Stage2 用來判斷「怎麼處理某個資料」的控制訊號（例如 op_code、b 的某幾個 bit、sub 這種旗標），一定要用「跟該筆資料同一拍被鎖存」的版本，不能混用「這一拍最新的」控制訊號去配「上一拍鎖存」的資料
* 這是這次 debug 過程中最常出現、也最關鍵的一種錯誤模式，移位邏輯（b[3]/b[4]）跟 overflow 判斷（sub）都各踩到一次

### 非阻塞賦值（<=）讀值的時機
* `<=` 賦值時，右邊讀到的是這次賦值前的舊值，賦值本身要等整個 block 結束才真的生效
* 如果讓 flag 這種輸出訊號繞經中繼暫存器（如 Z/N/C/V）再組合，容易讀到「慢一拍」的舊值，建議直接用當下算出的訊號組合，避免多繞一層

[回目錄](#toc)

---

<a id="m08d04"></a>

## 2026 年 8 月 4 日

## 今日成果探討：
### ALU_V2（pipeline）設計：
1. 完成 Testbench - alu_v2_tt，驗證 pipeline 版本功能，經多輪除錯後全數 PASS
2. 確認延遲精確為 2 個 clock cycle，跟設計預期的 2-stage pipeline 一致，功能上與 baseline（alu_v1）等價

* Simulation sources
  ```verilog
  module alu_v2_tt();
    
    reg clk;
    reg rst_n;
    reg [31:0]a, b;
    reg [2:0]op_code;
    wire [31:0]res;
    wire [3:0]flag;
    integer i;
    
    integer error_count; // 用於計算"error"次數
    integer test_count; // 用於計算"test"次數
    
    alu_v2 tt(
    .clk(clk),
    .rst_n(rst_n),
    .a(a),
    .b(b),
    .op_code(op_code),
    .res(res),
    .flag(flag)
    );
    
    task automatic check(
        input [31:0]t_a, // a的測試變數
        input [31:0]t_b, // b的測試變數
        input [2:0]t_op, // op_code的測試變數
        input [31:0]t_res, // res的測試變數
        input t_z, t_n, t_c, t_v // flag的測試變數
    );
        begin
            a = t_a; b = t_b; op_code = t_op;
            
            @(posedge clk); // 第1拍：鎖進 Stage1
            @(posedge clk); // 第2拍：鎖進 Stage2
            #1; // 確保讀值時 NBA（非阻塞賦值） 已經真正落地
            
            test_count = test_count + 1; // 每次開始測試 test_count 次數 +1
            if(res !== t_res || flag !== {t_z, t_n, t_c, t_v})begin // res 結果或 flag 結果不符
                error_count = error_count + 1; // 錯誤就把 error_count 次數 +1
                $display("[FAIL]：%0d, op_code = %b, a = %h, b = %h | got res = %h, flag = %b | t_res = %h, flag = %b",
                test_count, t_op, t_a, t_b, res, flag, t_res, {t_z, t_n, t_c, t_v});
            end
            else begin
                $display("[PASS]：%0d, op_code = %b", test_count, t_op);
            end
        end
    endtask
    
    initial clk = 0;
    always #5 clk = ~clk;   // 每5ns翻轉一次，週期10ns

    initial begin
        rst_n = 0;
        repeat (2) @(posedge clk);   // 讓 reset 訊號至少過2個clock edge
        rst_n = 1;
        @(posedge clk); // 多留一拍緩衝，讓 reset 解除跟第一筆資料錯開
        
        error_count = 0;
        test_count = 0;
        
        // 基本功能：ADD / SUB 
        check(32'h0000_00F0, 32'h0000_000F, 3'b000, 32'h0000_00FF, 0,0,0,0); // ADD
        check(32'h0000_00F0, 32'h0000_000F, 3'b001, 32'h0000_00E1, 0,0,1,0); // SUB
        
        // 邏輯運算：AND / OR / XOR
        check(32'hFF00_FF00, 32'h0F0F_0F0F, 3'b010, 32'h0F00_0F00, 0,0,0,0); // AND
        check(32'hFF00_FF00, 32'h0F0F_0F0F, 3'b011, 32'hFF0F_FF0F, 0,1,0,0); // OR
        check(32'hFF00_FF00, 32'h0F0F_0F0F, 3'b100, 32'hF00F_F00F, 0,1,0,0); // XOR
        
        // 針對電路容易出錯的地方各自設計測資
        check(32'hF123_4567, 32'h0000_0004, 3'b110, 32'hFF12_3456, 0,1,0,0); // SRA 符號延伸
        check(32'h7FFF_FFFF, 32'h0000_0001, 3'b000, 32'h8000_0000, 0,1,0,1); // ADD overflow
        check(32'hFFFF_FFFF, 32'h0000_0005, 3'b111, 32'h0000_0001, 0,0,0,0); // SLT：-1 < 5
        check(32'h0000_0001, 32'h0000_0000, 3'b101, 32'h0000_0001, 0,0,0,0); // shamt=0
        check(32'h0000_0001, 32'h0000_001F, 3'b101, 32'h8000_0000, 0,1,0,0); // shamt=31
        
        $display("\n測試完成：共 %0d 組，失敗 %0d 組", test_count, error_count);
        if(error_count == 0)begin
            $display("ALL TESTS PASSED");
        end
        $finish;       
    end  
  ```

* 模擬結果
<img width="213" height="257" alt="image" src="https://github.com/user-attachments/assets/e6e79d99-8720-451a-ae4d-08f9bbb5e3b7" />

## 遇到的困難與解決方案：
### 問題1：clk 沒有持續產生方波
* 原因：只寫了 `#10 clk = ~clk;` 一次，之後沒有任何機制讓 clk 持續振盪，DUT 完全不會觸發
* 解法：改成 `initial clk = 0; always #5 clk = ~clk;` 持續產生週期性方波

### 問題2：check() 沒有等待 clock edge，也沒處理 pipeline 延遲
* 原因：賦值後立刻比對，沒有等任何 posedge clk；alu_v2 是 2-stage pipeline，結果要 2 拍後才會反映到 res/flag
* 解法：在賦值與比對之間加上 `@(posedge clk)` 兩次

### 問題3：reset 沒有撐過完整 clock cycle 就結束
* 原因：`rst_n = 0` 之後沒有等待任何 clock edge 就直接動作
* 解法：用 `repeat(2) @(posedge clk);` 讓 reset 訊號至少過 2 個 clock edge 再解除

### 問題5（花最多輪才找到原因）：加了正確拍數還是持續 FAIL，且結果連續多輪完全相同
* 排查過程：一開始懷疑是 Vivado 沒有重新編譯到最新程式碼（用 Relaunch、Reset Output Products、甚至手動清除 xsim 編譯產物都懷疑過），但檢查 RTL 、改了多次 testbench，數值依然完全相同
* 真正原因：**NBA（非阻塞賦值）取樣時機的競爭條件（race condition）**—— 在 RTL 的 DUT 內 `res <= final_res;` 是非阻塞賦值，實際生效發生在該次 posedge 的 NBA 更新區；但 testbench 裡 `@(posedge clk);` 恢復執行後緊接著的 blocking 讀值敘述，發生時機比 NBA 真正生效還早，讀到的是「這次更新前」的舊值
* 解法：在最後一次 `@(posedge clk);` 之後加上 `#1;`，確保讀值時 NBA 已經真正落地，加上後全數 PASS

## 關鍵知識/詞彙：
### NBA（非阻塞賦值）與讀值時機的競爭條件
* `<=` 賦值在硬體上代表暫存器行為，模擬時的生效時機是在該次事件的 NBA 更新區，晚於同一時間點的 blocking 敘述
* 如果 testbench 在 `@(posedge clk)` 恢復執行後，立刻用 blocking 敘述去讀 DUT 的輸出訊號，有可能讀到「這次 edge 更新前」的舊值，因為讀值時機比 NBA 真正生效還早
* 標準解法：在讀值前多留一個極小延遲（如 `#1`），或改成在 `@(negedge clk)` 讀值，確保 NBA 已經真正落地

### Debug 過程的啟示
* 「結果不對」不一定代表「設計邏輯錯了」，也可能是「觀察／取樣的時機不對」，兩者要分開排查，不要一路只往 RTL 邏輯或環境快取的方向找

[回目錄](#toc)

---

<a id="m08d05"></a>

## 2026 年 8 月 5 日

## 今日成果探討：
### ALU 設計：
### 32bit_ALU_V2（pipeline） - 第一次 Synthesis + Implementation 結果，並記錄收斂到 WNS 接近 0 的結果
* Constraints sources - 1st
```
create_clock -period 20 -name clk [get_ports clk]
```

* Constraints sources - 2nd
```
create_clock -period 6 -name clk [get_ports clk]
```

* Constraints sources - 3rd
```
create_clock -period 5 -name clk [get_ports clk]
```

* Constraints sources - 4th
```
create_clock -period 4.5 -name clk [get_ports clk]
```

* 模擬結果
1. period 20：
   * 反推 Fmax：`(20 - 14.489) = 5.511ns -> Fmax ≈ 1000 / 5.511 ≈ 181.5 MHz`
<img width="1336" height="89" alt="image" src="https://github.com/user-attachments/assets/9c8a5dec-93aa-4fea-8864-44167cd95726" />

2. period 6：
   * 反推 Fmax：`(6 − 1.327) = 4.673ns -> Fmax ≈ 1000 / 4.673 ≈ 214.0 MHz`
<img width="1335" height="89" alt="image" src="https://github.com/user-attachments/assets/5c21149f-dcb8-46ba-be32-c51a4055ca4b" />

3. period 5：
   * 反推 Fmax：`(5 − 0.751) = 4.249ns -> Fmax ≈ 1000 / 4.249 ≈ 235.3 MHz`
<img width="1334" height="88" alt="image" src="https://github.com/user-attachments/assets/a1f26036-345d-4680-9d55-7353304710fe" />

4. period 4.5：
   * 反推 Fmax：`(4.5 − 0.551) = 3.949ns -> Fmax ≈ 1000 / 3.949 ≈ 253.2 MHz`
<img width="1334" height="90" alt="image" src="https://github.com/user-attachments/assets/2dbb2fc8-a190-44de-8fe9-cfb091fc207f" />

### ALU_V2（Pipeline）最終基準線數據
* Period = 4.5 ns, WNS = 0.551 ns
* Fmax ≈ 253.2 MHz
* LUT = 317, FF = 172

### Baseline vs Pipeline 最終對照表

| 項目 | Baseline（alu_v1） | Pipeline（alu_v2, 2-stage） |
|---|---|---|
| Period（收斂值） | 7.2 ns | 4.5 ns |
| WNS | 0.516 ns | 0.551 ns |
| Fmax | ≈ 149.6 MHz | ≈ 253.2 MHz |
| LUT | 327 | 317 |
| FF | 103 | 172 |
| Latency | 1 cycle | 2 cycle |

### 說明
1. Baseline 版本是純組合邏輯，加法器用 Ripple Carry Adder，關鍵路徑是進位一路傳到最高位，限制了整體時脈上限，收斂後 Fmax 約 149.6MHz。
   
2. Pipeline 版本把資料路徑切成 2 個 stage，中間插入暫存器，把原本一次算完的長路徑拆成兩段較短的路徑，收斂後 Fmax 約 253.2MHz，相較 baseline 提升約 1.69 倍。
   
3. trade-off ：
   * 用「面積換取速度」換來的：FF 用量從 103 增加到 172（多了約 69 顆暫存器，用於 Stage1/Stage2 之間鎖存中繼資料）
   * LUT 用量反而略降（327→317），代表邏輯本身沒有變複雜，資源增加主要來自新增的暫存器，不是額外的運算邏輯。
   * Latency 則從 1 cycle 增加為 2 cycle
   * 犧牲單筆資料的延遲，換取整體吞吐量（throughput）與可運作頻率的提升。

4. 兩個版本的功能都用同一組 testbench 驗證過，結果完全等價，確保這組時序數據的比較是建立在功能正確、公平的基準。

## 未來優化方向（依 Timing Report 的 Net/Logic Delay 比例修正）
1. Timing Report
<img width="1062" height="387" alt="image" src="https://github.com/user-attachments/assets/6beb2c5e-173a-4285-907e-b0ef765f42f5" />

* Worst Path 前幾名的 Net Delay 都明顯大於 Logic Delay（例如 Path1: Logic=1.202ns, Net=2.611ns），且 High Fanout 高達16~32
* 代表瓶頸主要來自控制訊號（op_code_stg1、b_stg1[4]）扇出過大造成的繞線延遲

2. 優化方向：降低高扇出控制訊號的負載，而非搬動運算邏輯
* op_code_stg1 要同時驅動 Stage2 裡的移位選擇、final_res 的 8-way mux、flag 邏輯，扇出大
* 可以考慮的做法：
  * 在 Stage1 鎖存後，提早把 op_code_stg1 解碼成 one-hot 控制訊號，讓每條下游邏輯只接自己需要的那一條 select 線，而不是所有邏輯都共用同一組 3-bit bus，降低單一訊號的扇出數
  * 對高扇出訊號下 MAX_FANOUT 屬性限制，讓 Vivado 在 synthesis 階段主動做訊號複製（從 `res_reg[31]_lopt_replica` 這個命名可以看出，Vivado 已自動幫 res_reg[31] 做過一次複製優化，代表工具本身也判斷這是扇出問題，可以再手動加強）
* 優化不能只停留在架構設計，實際的 layout/繞線行為也會回頭影響該怎麼調整 RTL

## 關鍵知識/詞彙：
### 降低扇出的兩種做法
1. **提早解碼成 one-hot**：把一個多用途、被到處讀取的訊號（例如 op_code），提前轉換成多條各自獨立、各自代表單一意義的線（is_add、is_sub...），讓下游邏輯各自只接自己需要的那一條，分散單一訊號的驅動負擔，屬於 RTL 設計面的優化
2. **MAX_FANOUT 屬性**：透過 XDC 對特定訊號下扇出限制的約束，讓 Vivado 自動把超過門檻的訊號複製成多份分擔負擔，屬於工具層面的輔助手段，不需要更動 RTL 邏輯

### 為何產生_replica 
<img width="328" height="58" alt="image" src="https://github.com/user-attachments/assets/ce8cfae4-3dcd-429b-a2a8-a684708bfdd5" />

* Vivado 有時會自動判斷扇出過大並主動做訊號複製，產生類似 `_replica` 命名的訊號，代表工具本身已經在處理這類問題，可以透過約束加強這個機制

### Timing Report 的 Logic Delay vs Net Delay
* Logic Delay：訊號經過邏輯閘本身運算所花的時間
* Net Delay：訊號在實體接線上傳遞所花的時間（受扇出、繞線距離影響）
* 兩者比例可以幫助判斷關鍵路徑慢的根本原因：Logic Delay 高代表邏輯層數太深，Net Delay 高代表扇出/繞線是瓶頸，優化方向會完全不同

[回目錄](#toc)

---
<a id="m08d10"></a>

## 2026 年 8 月 10 日

## 今日進度：
### 資料：
1. Digital Design and Computer Architecture (ARM / RISC-V Edition) - ALU 管道化（Pipelining）、組合邏輯收斂與資源共享（Resource Sharing）、One-Hot State/Decoder 編碼優化。
2. Advanced ASIC Chip Synthesis: Using Synopsys® Design Compiler® Physical Compiler® and PrimeTime® - High Fanout 訊號對物理佈線（Routing）的寄生電容效應、Net Delay vs. Logic Delay 的消長關係、Timing Closure 調校策略。
3. Verilog HDL: A Guide to Digital Design and Synthesis - always @(*) 組合邏輯與推導 Flip-Flop（Clock Enable / Latch 避免）的 RTL 最佳撰寫範本。
4. AMD / Xilinx Vivado Design Suite User Guide: Design Analysis and Closure Techniques (UG906) - Section: High Fanout Net Optimization / Timing Report Analysis
5. AMD / Xilinx Vivado Design Suite User Guide: Synthesis (UG901) - Synthesis Attributes: max_fanout & Resource Sharing
6. Intel (Altera) Quartus Prime Standard Edition Handbook Volume 2: Design Implementation and Optimization - Section: Duplicate Registers for Fanout Control


## 關鍵知識/詞彙：
### FPGA/ASIC 硬體設計與 Timing Closure 優化指南

### 扇出（Fanout）與其影響
* **扇出 (Fanout)**：指單一輸出訊號（如暫存器 Q 端或邏輯閘輸出）所驅動的**下游輸入端（Loads）總數量**。
* **物理影響**：
  * **電容效應 (Capacitance)**：驅動的負載越多，金屬線路的總寄生電容越大，訊號充放電變慢（Slew Rate 惡化）。
  * **長途佈線 (Routing Distance)**：訊號需要透過 FPGA 的 Interconnect 金屬線拉去晶片上多個分散的角落。
* **現象**：Timing Report 中呈現 **$\text{Net Delay} \gg \text{Logic Delay}$**（佈線延遲遠大於邏輯延遲）。

### 降低扇出（High Fanout）的核心做法

* 解決高扇出問題通常從 **「RTL 架構設計面」** 與 **「EDA 工具約束面」** 兩大維度切入：

1. 方案一：RTL 設計面 — 提早解碼 / 集中收斂 (Architecture Optimization)

* **概念**：將原本多用途、多位元的編碼訊號（如 3-bit `op_code`），由「末端被動詢問」改為「源頭一次解完/集中收斂」。
* **優化方式**：
  1. **One-Hot 解碼**：在源頭將訊號轉換為獨立專線（`is_add`, `is_sub`），讓各子模組只接收專屬控制線，分散負載。
  2. **組合邏輯收斂 (Multiplexing)**：在進入下一級 DFF 前，透過 `always @(*)` 的 MUX 先將各模組算好的結果收斂成單一匯流排（如 `final_res`）。
* **優點**：
  * **大幅降低扇出**：控制訊號負載從 $N$ 降至個位數。
  * **資源共享 (Resource Sharing)**：避免 EDA 工具合成出多套重複的大型 MUX，顯著**節省 LUT 資源**。
  * **消除 Enable 腳位**：避免合成出帶有 Clock Enable (CE) 的多餘 Flip-Flop 控制線。

2. 方案二：工具約束面 — `MAX_FANOUT` 屬性 (Implementation Optimization)

* **概念**：不更動 RTL 邏輯，透過 XDC 約束或 RTL 屬性指示合成工具（如 Vivado）自動進行 **暫存器複製（Register Duplication）**。
* **運作機制**：
  ```text
  [原本] Reg_A ─────────────────► 負載 1 ~ 100 (Fanout = 100, Net Delay 爆表)

  [複製後] Reg_A_1 ─────────────► 負載 1 ~ 50  (Fanout = 50)
           Reg_A_2 (Replica) ───► 負載 51 ~ 100 (Fanout = 50)
  ```
* 範例程式：
	* Verilog RTL 屬性
 	```
  	(* max_fanout = 16 *) reg [2:0] op_code_stg1;
  	``` 

   * XDC 約束檔
	```
     set_property MAX_FANOUT 16 [get_nets op_code_stg1_reg[*]]
    ```
  

[回目錄](#toc)

---
<a id="m08d11"></a>

## 2026 年 8 月 11 日

## 今日成果探討：
### ALU 設計優化：
### 32bit_ALU_V2（pipeline） - 主動重構，把邏輯運算與 SLT 先獨立拆成一個組合邏輯，Stage1 暫存器改成**每拍無條件更新**：

* 程式碼
```verilog
`timescale 1ns / 1ps
//////////////////////////////////////////////////////////////////////////////////
// Company: 
// Engineer: 
// 
// Create Date: 2026/08/03 10:00:47
// Design Name: 
// Module Name: alu_v2
// Project Name: 
// Target Devices: 
// Tool Versions: 
// Description: 
// 
// Dependencies: 
// 
// Revision:
// Revision 0.01 - File Created
// Additional Comments:
// 
//////////////////////////////////////////////////////////////////////////////////


module alu_v2(
    input clk,
    input rst_n,
    input [31:0]a,
    input [31:0]b,
    input [2:0]op_code,
    output reg[31:0]res,
    output reg[3:0]flag
);

// --- stag1：前半段運算　＋　暫存器（stag1 registers）---

    //構建3個 32bit 暫存器用於 barrel shifter
    //Shamt 選用 b[0] ~ b[2] 判斷移動幾個 bit
    wire [31:0]s1_l, s2_l, s3_l; 
    wire [31:0]s1_r, s2_r, s3_r;
    
    // 構建共用的 33-bit 加減法邏輯（在 case 外面算）
    wire sub;
    wire [31:0]b_op;
    wire [32:0]add_sub;

    assign sub = (op_code == 3'b001); // op_code == 3'b001，執行減法
    assign b_op = b ^ {32{sub}}; // 將 b 逐位元反相
    assign add_sub = {1'b0, a} + {1'b0, b_op} + sub; // ADD: a+b；SUB: a + ~b + 1（2補數，+1 由 sub 提供）
    
    // b[0] ~ b[2] 的 logic_shift_left
    assign s1_l = (b[0]) ? {a[30:0], 1'b0} : a;
    assign s2_l = (b[1]) ? {s1_l[29:0], 2'b00} : s1_l;
    assign s3_l = (b[2]) ? {s2_l[27:0], 4'b0000} : s2_l;
    
    // b[0] ~ b[2] 的 arithmetic_shift_right
    assign s1_r = (b[0]) ? {a[31], a[31:1]} : a;
    assign s2_r = (b[1]) ? {{2{a[31]}}, s1_r[31:2]} : s1_r;
    assign s3_r = (b[2]) ? {{4{a[31]}}, s2_r[31:4]} : s2_r;
    
    // 構建 stage1 -> stage2 中間暫存器
    reg [31:0]a_stg1, b_stg1;
    reg [2:0]op_code_stg1;
    reg [32:0]add_sub_stg1;
    reg [31:0]b_op_stg1;
    reg [31:0]shift_stg_l;
    reg [31:0]shift_stg_r;
    reg [31:0]res_stg1;
    
    
    reg [31:0]res_com1;
    always@(*)begin
        case(op_code)
            3'b010 : res_com1 = a & b;
            3'b011 : res_com1 = a | b;
            3'b100 : res_com1 = a ^ b;
            3'b111 : res_com1 = ($signed(a) < $signed(b)) ? 32'd1 : 32'd0;
            default : res_com1 = 0;
        endcase
    end
    
    
    // 前半段資料 -> stage 1
    always@(posedge clk)begin
        if(~rst_n)begin
            a_stg1 <= 0;
            b_stg1 <= 0;
            b_op_stg1 <= 0;
            op_code_stg1 <= 0;
            add_sub_stg1 <= 0;
            shift_stg_l <= 0;
            shift_stg_r <= 0;
            res_stg1 <= 0;
        end
        else begin
            a_stg1 <= a;
            b_stg1 <= b;
            b_op_stg1 <= b_op;
            op_code_stg1 <= op_code;
 
            add_sub_stg1 <= add_sub; // +、- 法運算結果存儲
            shift_stg_l <= s3_l; // b[0] ~ b[3] 移位結果存儲
            shift_stg_r <= s3_r; // b[0] ~ b[3] 移位結果存儲
            
            res_stg1 <= res_com1;     
        end   
    end
    // --- stag1：前半段運算　＋　暫存器（stag1 registers）結束---

    // --- stag2：後半段運算　＋　暫存器（stag2 registers）---
    
    //構建2個 32bit 暫存器用於 barrel shifter
    //Shamt 選用 b_stg1[3] ~ b_stg1[4] 判斷移動幾個 bit
    wire [31:0]s4_l, shift_l_res;
    wire [31:0]s4_r, shift_r_res;
    
    // b_stg1[3] ~ b_stg1[4] 的 logic_shift_left
    assign s4_l = (b_stg1[3]) ? {shift_stg_l[23:0], 8'b00000000} : shift_stg_l;
    assign shift_l_res = (b_stg1[4]) ? {s4_l[15:0], 16'b0000000000000000} : s4_l;
    // b_stg1[3] ~ b_stg1[4] 的 arithmetic_shift_right
    assign s4_r = (b_stg1[3]) ? {{8{a_stg1[31]}}, shift_stg_r[31:8]} : shift_stg_r;
    assign shift_r_res = (b_stg1[4]) ? {{16{a_stg1[31]}}, s4_r[31:16]} : s4_r;
    
    // 構建進位與溢位判斷
    wire carry_stg1;
    wire overflow_stg1;
    assign carry_stg1 = add_sub_stg1[32]; //進位判斷 
    assign overflow_stg1 = (~(a_stg1[31] ^ b_op_stg1[31])) && (a_stg1[31] ^ add_sub_stg1[31]); //溢位判斷
    
    // stage 1 -> stage 2（final_res）
    reg [31:0] final_res;
    always @(*) begin
        case(op_code_stg1)
            3'b000 : final_res = add_sub_stg1[31:0];
            3'b001 : final_res = add_sub_stg1[31:0];
            3'b010 : final_res = res_stg1;
            3'b011 : final_res = res_stg1;
            3'b100 : final_res = res_stg1;
            3'b101: final_res = shift_l_res;
            3'b110: final_res = shift_r_res;
            3'b111 : final_res = res_stg1;
            default: final_res = 0;
        endcase
    end
    
    // stage 2 -> resault
    always@(posedge clk)begin
        if(~rst_n)begin
            res <= 0;
            flag <= 0;
        end
        else begin
            res <= final_res; // 直接用統一選好的值，case 不用重複寫兩次
            // Z/N 對每種運算都更新，C/V 只在 ADD/SUB 才有意義
            flag <= {(final_res == 32'd0), final_res[31],
             ((op_code_stg1==3'b000)||(op_code_stg1==3'b001)) ? carry_stg1    : 1'b0,
             ((op_code_stg1==3'b000)||(op_code_stg1==3'b001)) ? overflow_stg1 : 1'b0};
        end   
    end
    // --- stag2：後半段運算　＋　暫存器（stag2 registers）結束---   
    
endmodule	
```

* 模擬結果
<img width="287" height="309" alt="image" src="https://github.com/user-attachments/assets/640080aa-90f9-4679-a364-16d5d0bfe988" />
<img width="1901" height="105" alt="image" src="https://github.com/user-attachments/assets/57a03d44-5b31-4280-8c29-92d10fc70e0e" />
<img width="1645" height="390" alt="image" src="https://github.com/user-attachments/assets/35c5b00a-2fd0-4700-b99a-9d226f4368c4" />

### ALU_V2（Pipeline）基準線數據
* Period = 4.5 ns, WNS = 0.473 ns
* Fmax ≈ (4.5-0.473)=4.027ns → Fmax≈248.3MHz MHz
* LUT = 392, FF = 171

* 效果：四個暫存器每拍都拿到組合邏輯即時算出的新鮮值，徹底排除「case 分支沒列到、讀到殘留舊值」這類問題，也避免被合成器推斷成帶 load-enable 的非預期結構；Stage2 仍靠 `op_code_stg1` 從 `final_res` 正確挑選來源，功能不受影響
* Trade-off：每拍所有暫存器都會翻動（即使跟當拍運算無關），會多耗一點動態功耗，是刻意的簡潔度/穩定度換功耗的設計取捨


## 關鍵知識/詞彙
### 下階段優化考量
1. PPA / 暫存器面積優化：精簡 Stage 1 至 Stage 2 跨級暫存器

* **原設計瓶頸 (Baseline Bottleneck)：**
  觀察 Stage 2 邏輯發現，跨級暫存器存在大量的無效鎖存（Redundant Latching）：
  * `a_stg1` (32-bit)：在 Stage 2 僅用於最高位元 `a_stg1[31]`（算術右移 Sign bit 與溢位 $V$ 判斷）。
  * `b_stg1` (32-bit)：在 Stage 2 僅用於 `b_stg1[4:3]`（Barrel Shifter 後兩階移位）。

* **優化策略 (Optimization Strategy)：**
  取消完整 32-bit 暫存器的宣告，改為僅精準鎖存所需的關鍵位元：
  * `a_sign_stg1` (1-bit) $\leftarrow$ `a[31]`
  * `shamt_stg2` (2-bit) $\leftarrow$ `b[4:3]`

* **改善效益 (Benefits)：**
  在 RTL 層級直接**削減 61 個 Flip-Flops (FF)**。雖然 EDA 工具（如 Vivado Synthesis）具備 Register Pruning 機制，但由設計者在 RTL 主動精確宣告，能確保硬體架構的確定性並降低邏輯合成風險。

2. 邏輯運算單元優化：SLT (Set Less Than) 共享加減法器結果

* **原設計瓶頸 (Baseline Bottleneck)：**
  在 Stage 1 中使用 `$signed(a) < $signed(b)` 進行有號數比較，會導致綜合工具（Synthesis Tool）額外合成出一組獨立的 32-bit 符號比較器（Signed Comparator），增加不必要的晶片面積與 Critical Path 延遲。

* **優化策略 (Optimization Strategy)：**
  利用補數算術邏輯，有號數比較 $A < B$ 在數學上完全等同於判斷 $A - B$ 結果的**負號（Sign Bit, $S_{31}$）與溢位（Overflow, $V$）**。SLT 運算可直接移至 Stage 2，共享加減法器的運算結果：

  $$\text{SLT} = S_{31} \oplus V$$

* **改善效益 (Benefits)：**
  直接**省去 Stage 1 一組 32-bit 比較器**的硬體邏輯閘與連線延遲，有效減輕 Stage 1 的組合邏輯負載並提升時脈頻率（$F_{max}$）。


### SLT (Set Less Than) 邏輯運算與硬體實現原理

* 在 2 補數算術邏輯單元（ALU）中，有號數大小比較 $A < B$（即 SLT 指令）可直接共享加減法器的運算結果，透過 **減法結果符號位元（Sign Bit, $S_{31}$）** 與 **溢位旗標（Overflow Flag, $V$）** 的 XOR 運算精準導出：

	* $$ \text{SLT} = S_{31} \oplus V $$
	* 其中：
		* $S_{31}$：減法運算結果的最高位元（`add_sub_stg1[31]`）
		* $V$：減法運算溢位旗標（`overflow_stg1`）
---

1. 判斷原理 (Core Principle)

判斷 $A < B$ 在計算機中等同於評估減法 $D = A - B$ 的結果是否為負數（$D < 0$）。

符號位元 $S_{31}$ 是否能正確反映結果的正負，取決於運算過程是否產生**溢位（Overflow）**：

### A. 無溢位發生 ($V = 0$)
減法結果落在 32-bit 有號數表示範圍內，$S_{31}$ 能真實代表運算結果的正負號：
* **$S_{31} = 1$**：代表 $A - B < 0 \implies A < B$，即 $\text{SLT} = 1$。
* **$S_{31} = 0$**：代表 $A - B \ge 0 \implies A \ge B$，即 $\text{SLT} = 0$。

> **邏輯公式：** $\text{SLT} = S_{31} \oplus 0 = S_{31}$

### B. 發生溢位 ($V = 1$)
溢位僅會發生於「異號相減」（正數減負數或負數減正數）。當 $V = 1$ 時，說明運算結果已超出 32-bit 表示極限，導致 $S_{31}$ 發生位元反轉（錯誤的符號），必須透過 XOR $V$ 修正：

* **狀況一：正數減負數 ($A \ge 0, B < 0$)**
  * **數學本質：** $A$ 必定大於 $B$，因此 $A < B$ 應為 **假 ($0$)**。
  * **硬體現象：** $A - B$ 正數數值過大產生**上溢（Overflow）**，導致 $S_{31} = 1$（錯誤地呈現負號）。
  * **XOR 校正：** $S_{31} \oplus V = 1 \oplus 1 = \mathbf{0}$ （成功修正為正確的 $0$）。

* **狀況二：負數減正數 ($A < 0, B \ge 0$)**
  * **數學本質：** $A$ 必定小於 $B$，因此 $A < B$ 應為 **真 ($1$)**。
  * **硬體現象：** $A - B$ 負數數值過小產生**下溢（Underflow）**，導致 $S_{31} = 0$（錯誤地呈現正號）。
  * **XOR 校正：** $S_{31} \oplus V = 0 \oplus 1 = \mathbf{1}$ （成功修正為正確的 $1$）。

2. 真值表總結 (Truth Table)

| 溢位旗標 ($V$) | 符號位元 ($S_{31}$) | 硬體實際產生的現象 | 數學真實狀況 | $\text{SLT} = S_{31} \oplus V$ |
| :---: | :---: | :--- | :--- | :---: |
| **0** | **0** | 無溢位，結果為正數或 0 | $A \ge B$ | **0** |
| **0** | **1** | 無溢位，結果為負數 | $A < B$ | **1** |
| **1** | **0** | 負減正發生下溢，結果被拉回正數 | $A < B$ | **1** |
| **1** | **1** | 正減負發生上溢，結果被拉回負數 | $A \ge B$ | **0** |
---

## 3. 硬體效益 (Hardware Benefit)

* 利用 $S_{31} \oplus V$：
1. **面積優化：** 僅需額外增加一個 **2-input XOR 邏輯閘**，無需合成複雜的 32-bit 專用符號比較器（Signed Comparator）。
2. **時序優化：** 完全共享加減法器（Adder/Subtractor）的運算路徑，大幅節省晶片面積並優化關鍵路徑（Critical Path）延遲。

[回目錄](#toc)

---
<a id="m08d12"></a>

## 2026 年 8 月 12 日

## 今日進度：
### 刷題：複習 HDLBits 7/3 - 8/11 進度；完成 HDLBits 的 Shift Registers。

## 遇到的困難與解決方案：
### Exams/2014 q4b
<img width="1214" height="844" alt="image" src="https://github.com/user-attachments/assets/351e30f6-f364-4a48-b2a9-2a7d25b969ca" />

1. 問題：
* **多重驅動衝突 (Multiple Drivers Error)**：
   * 在 `top_module` 中同時使用子模組 (`MUXDFF inst0(...)`) 與 `always @(posedge clk)` 區塊對相同的輸出埠 (`LEDR`) 進行指派。
   * **硬體觀念**：在數位電路中，一根導線 (Wire) 不能同時被兩個邏輯閘的輸出端驅動，否則會造成訊號衝突（短路/未知態 `X`）。
* **架構分工模糊 (Lack of Separation of Concerns)**：
   * 忽視了 `MUXDFF` 內部應包含 MUX 多路選擇器邏輯，導致頂層模組既做腳位串接又做邏輯判斷，失去模組化的意義。

2. 程式
```verilog
  	module top_module (
    input [3:0] SW,
    input [3:0] KEY,
    output [3:0] LEDR
); 
    
    
    MUXDFF inst0(
        .clk(KEY[0]),
        .q(LEDR[0])
    );
    MUXDFF inst1(
        .clk(KEY[0]),
        .q(LEDR[1])
    );
    MUXDFF inst2(
        .clk(KEY[0]),
        .q(LEDR[2])
    );
    MUXDFF inst3(
        .clk(KEY[0]),
        .q(LEDR[3])
    );
    
    always@(posedge KEY[0])begin
        case({KEY[1], KEY[2]})
            2'b00 : LEDR <= LEDR;
            2'b01 : LEDR <= SW;
            2'b10 : LEDR <= KEY[3];
            2'b11 : LEDR <= SW;
        endcase
    end

endmodule

module MUXDFF(
    input clk,
    input d,
    output q
);
    
    always@(posedge clk)begin
    	q <= d;
    end

endmodule
```

### Exams/ece241 2013 q12
<img width="1213" height="613" alt="image" src="https://github.com/user-attachments/assets/4888ad9d-2d7a-45af-9a8d-c95ea2f529e3" />

1. 問題：
* **多重驅動衝突 (Multiple Drivers Error)**：
   * 在頂層模組中同時實體化了 8 個 `dff8` (`inst0` ~ `inst7`)，且每一個子模組都將其 `Z` 腳位連接到頂層的 `output Z`。
   * **硬體觀念**：多個輸出端同時驅動同一根導線會造成訊號衝突（短路 / 未知態 `X`）。
     
* **時序與組合邏輯混淆 (Sequential vs. Combinational Misunderstanding)**：
   * 原設計將讀取選擇器（`case({A, B, C})`）寫在 `always @(posedge clk)` 的 `else` 分支內。
   * **問題所在**：
     * 當 `enable = 1`（進行移位寫入）時，`else` 不會執行，導致 `Z` **無法更新**。
     * LUT / RAM 的讀取動作（Random Access）本質上是 **組合邏輯 (Multiplexer)**，應該隨時反映 `{A, B, C}` 的位址變化，而不應該等待 `clk` 上升觸發或受 `enable` 控制。

2. 程式
```verilog
  	module top_module (
    input clk,
    input enable,
    input S,
    input A, B, C,
    output Z ); 
    
    dff8 inst0(
        .clk(clk),
        .enable(enable),
        .d(S),
        .A(A),
        .B(B),
        .C(C),
        .Z(Z) 
    );
    dff8 inst1(
        .clk(clk),
        .enable(enable),
        .A(A),
        .B(B),
        .C(C),
        .Z(Z) 
    );
    dff8 inst2(
        .clk(clk),
        .enable(enable),
        .A(A),
        .B(B),
        .C(C),
        .Z(Z) 
    );
    dff8 inst3(
        .clk(clk),
        .enable(enable),
        .A(A),
        .B(B),
        .C(C),
        .Z(Z) 
    );
    dff8 inst4(
        .clk(clk),
        .enable(enable),
        .A(A),
        .B(B),
        .C(C),
        .Z(Z) 
    );
    dff8 inst5(
        .clk(clk),
        .enable(enable),
        .A(A),
        .B(B),
        .C(C),
        .Z(Z) 
    );
    dff8 inst6(
        .clk(clk),
        .enable(enable),
        .A(A),
        .B(B),
        .C(C),
        .Z(Z) 
    );
    dff8 inst7(
        .clk(clk),
        .enable(enable),
        .A(A),
        .B(B),
        .C(C),
        .Z(Z) 
    );
    
    
endmodule

module dff8(
    input clk,
    input enable,
    input d,
    input A, B, C,
    output Z,
    output [7:0]q
);
    
    always@(posedge clk)begin
        if(enable)begin
            q[0] <= d;
            q[1] <= q[0];
            q[2] <= q[1];
            q[3] <= q[2];
            q[4] <= q[3];
            q[5] <= q[4];
            q[6] <= q[5];
            q[7] <= q[6];
        end
        else begin
            case({A, B, C})
                3'b000 : Z <= q[0];
                3'b001 : Z <= q[1];
                3'b010 : Z <= q[2];
                3'b011 : Z <= q[3];
                3'b100 : Z <= q[4];
                3'b101 : Z <= q[5];
                3'b110 : Z <= q[6];
                3'b111 : Z <= q[7];
            endcase
        end
    end
    
endmodule
```


### 解法：
### Exams/2014 q4b
1. **頂層模組 (`top_module`)**：專注於硬體連線 (Wiring/Instantiation)，**完全移除 `always` 區塊**，避免重複驅動 `LEDR`。
2. **子模組 (`MUXDFF`)**：將 MUX 選擇邏輯（`L` 判斷是載入 `R` 還是移位 `w`）與 D-Flip-Flop 包裹在子模組內部。

3. 程式碼
  ```verilog
  module top_module (
    input [3:0] SW,
    input [3:0] KEY,
    output [3:0] LEDR
	); //
    
	    MUXDFF inst0(
	        .clk(KEY[0]),
	        .E(KEY[1]),
	        .L(KEY[2]),
	        .w(LEDR[1]),
	        .R(SW[0]),
	        .q(LEDR[0])
	    );
	    
	    MUXDFF inst1(
	        .clk(KEY[0]),
	        .E(KEY[1]),
	        .L(KEY[2]),
	        .w(LEDR[2]),
	        .R(SW[1]),
	        .q(LEDR[1])
	    );
	    
	    MUXDFF inst2(
	        .clk(KEY[0]),
	        .E(KEY[1]),
	        .L(KEY[2]),
	        .w(LEDR[3]),
	        .R(SW[2]),
	        .q(LEDR[2])
	    );
	    
	    MUXDFF inst3(
	        .clk(KEY[0]),
	        .E(KEY[1]),
	        .L(KEY[2]),
	        .w(KEY[3]),
	        .R(SW[3]),
	        .q(LEDR[3])
	    );
	
	endmodule
	module MUXDFF (
    input clk,
    input w, E, L, R,
    output q
	);
    
    	always@(posedge clk)begin
        	case({E, L})
        		2'b00 : q <= q;
            	2'b01 : q <= R;
            	2'b10 : q <= w;
            	2'b11 : q <= R;
        	endcase
    	end

	endmodule
  ```

### Exams/ece241 2013 q12
1. **無需拆分 8 個子模組**：`top_module` 本身即包含一個 8-bit 的移位暫存器 (`reg [7:0] q`)。
2. **寫入邏輯（時序邏輯）**：當 `enable = 1` 時，在 `posedge clk` 將 `S` 移入 `q[0]`。
3. **讀取邏輯（組合邏輯）**：直接利用動態索引 `assign Z = q[{A, B, C}];` 實作 8-to-1 MUX，確保讀取獨立且無延遲。

5. 程式碼
  ```verilog
  module top_module (
    input clk,
    input enable,
    input S,
    input A, B, C,
    output Z
);

    reg [7:0] q;

    // 寫入部分：當 enable=1 時，進行 8-bit 移位 (Sequential Logic)
    always @(posedge clk) begin
        if (enable) begin
            // S 輸入給 Q[0]，其他位元向高位移（Q[0]->Q[1]->...->Q[7]）
            q <= {q[6:0], S}; 
        end
    end

    // 讀取部分：以 {A, B, C} 作為位址選出對應的 Q[i] (Combinational Logic)
    assign Z = q[{A, B, C}];

endmodule
  ```

## 關鍵知識/詞彙：
### 移位暫存器與 LFSR (Linear-Feedback Shift Register)

1. 核心觀念
* **Fibonacci vs. Galois 架構**：
  * **Fibonacci 型**：多個 Taps 經過多層 XOR 再回授至輸入端，組合邏輯延遲較高。
  * **Galois 型**：回授訊號（通常為 `q[0]`）直接拉出，並行插入到各 Tap 之間的 XOR 閘，**關鍵路徑僅經過 1 個 XOR 閘**，更易達到 Timing Closure。
* **位元運算技巧**：
  * **右移與回授**：`q <= {q[0], q[31:1]}` 實現了「將最高位填入回授 `q[0]`」與「其餘位元右移一階」。
  * **特定 Tap 更新**：在非阻塞指派 (`<=`) 下，可直接用 `q[tap] <= q[tap+1] ^ q[0];` 覆蓋特定位置。

2. 常見踩雷點
* **狀態鎖死 (Lockup)**：以 XOR 為基礎的 LFSR **絕對不能初始化為全 0**（全 0 經過 XOR 結果永遠為 0），重置時必須載入非零 Seed（如 `5'h1`）。
* **陣列越界 (Out of Bounds)**：使用 `for` 迴圈處理位元時，務必注意 0-based 索引（如 32-bit 的最高位為 `q[31]`，而非 `q[32]`）。

---

### 模組化設計與訊號驅動規則 (Submodules & Drivers)

1. 核心觀念
* **職責分離 (Separation of Concerns)**：
  * **子模組 (Submodule)**：專注於組合與時序邏輯運算（如包含 MUX + DFF）。
  * **頂層模組 (Top Module)**：專注於硬體結構串接 (Structural Modeling)，**儘量避免在頂層使用 `always` 區塊與子模組同時操作同一訊號**。

2. 常見踩雷點
* **多重驅動衝突 (Multiple Drivers Error)**：
  * **現象**：同一訊號（如 `LEDR` 或 `Z`）同時被 `always` 區塊與子模組（`inst0`）驅動，或是多個子模組輸出接到同一導線。
  * **硬體本質**：多個邏輯閘輸出直接短路，導致未知態 (`X`)。
* **`reg` 與 `wire` 宣告混淆**：
  * 在 `always` 區塊內指派的變數（如 `q <= d;`），其埠型態必須明確宣告為 **`output reg`**。

---

### 時序與組合邏輯的邊界 (Sequential vs. Combinational)

1. 核心觀念
* ** Look-Up Table (3-LUT / RAM) 設計**：
  * **寫入 (Write)**：屬於**時序邏輯 (Sequential Logic)**，需受時脈 `clk` 與 `enable` 控制（如 `q <= {q[6:0], S};`）。
  * **讀取 (Read)**：屬於**組合邏輯 (Combinational Logic)**，本質為 Multiplexer (MUX)，應獨立於 `clk` 與 `enable`，隨時反映位址輸入（如 `assign Z = q[{A, B, C}];`）。

2. 最佳實踐 (Best Practices)
* **動態索引即 MUX**：在 Verilog 中使用 `q[index]` 可以極簡且精確地被合成器轉譯為多路選擇器 (MUX)，無需撰寫冗長的 `case` 敘述。
* **拼接運算符 `{}`**：優先使用 `{}` 進行位元拼接與移位（如 `{q[6:0], S}`），比編寫 `for` 迴圈更具可讀性且不容易出現語法錯誤。


[回目錄](#toc)

---
<a id="m08d13"></a>

## 2026 年 8 月 13 日

## 今日進度：
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L1 - L2](https://www.youtube.com/watch?v=ubhxKNlOlRg&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3)


## 關鍵知識/詞彙：
### 計算機系統抽象層級 (Layers of Abstraction)
<img width="438" height="585" alt="image" src="https://github.com/user-attachments/assets/891d39eb-f677-4c41-b5dd-72b94c6918f2" />

| 層級 | 英文名稱 | 範例與說明 |
| :--- | :--- | :--- |
| 頂層 | Problem | 實際欲解決的問題（如：AI 圖像識別） |
| | Algorithm | 解決問題的演算法（如：Quick Sort, CNN） |
| | Program/Language | 高階程式語言（如：C++, Python, Java） |
| | System Software | 作業系統、編譯器、組譯器（OS, Compilers） |
| 中介 | SW/HW Interface | 指令集架構 (ISA)：如 x86, ARM, RISC-V |
| | Micro-architecture | 處理器內部硬體實現（如：流水線、快取設計） |
| | Logic | 數位邏輯閘與電路（如：AND/OR/NAND、暫存器） |
| | Devices | 半導體元件（如：晶體管 Transistors, MOSFET） |
| 底層 | Electrons | 物理層與電子運動 |

* 關鍵概念：SW/HW Interface (ISA)：
	* 軟硬體的橋樑：介於系統軟體與底層硬體之間，是兩者溝通的標準協定。
	* 抽象化契約：定義了機器看得懂的指令集、暫存器（Registers）、記憶體定址模式與資料型態。軟體開發者只需針對 ISA 寫作/編譯，無需關心硬體底層電路的具體實現。
---
### 當前計算機架構的挑戰 (Computer Architecture Today)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/92e0b2df-2d4a-4565-b9f7-0299f55773fd" />

* 現代計算機架構正經歷重大範式轉移（Paradigm Shift），主要推動因素與面對的難題如下：
	* 巨量數據需求 (Data Hunger)：AI 與數據密集型應用的快速崛起。
	* 功耗/散熱限制 (Power Constraints)：功耗牆限制了單核頻率的無限制提升。
	* 設計複雜度 (Design Complexity)：晶片規模與驗證難度大幅增加。
	* 技術微縮困難 (Technology Scaling)：摩爾定律（Moore's Law）與鄧納德縮放定律（Dennard Scaling）放緩。
	* 記憶體瓶頸 (Memory Bottleneck)：「記憶體牆」問題，即 CPU 算力遠快於 DRAM 存取速度。
	* 資安與硬體漏洞 (Security & Privacy)：如 Spectre、Meltdown 及 Rowhammer 攻擊。
---
### 硬體實現技術比較 (Hardware Platforms)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d794b7e9-79e9-421f-9ba2-5aee9b721454" />

| 比較項目 | 微處理器 (Microprocessors) | FPGA | ASIC |
| :--- | :--- | :--- | :--- |
| 特性 | 通用構件（CPU/GPU） | 可重新組態的硬體，極具彈性 | 完全客製化的專用晶片 |
| 開發時間 | 幾分鐘（撰寫軟體） | 幾天（邏輯合成與佈局） | 幾個月（實體光罩與下片） |
| 相對效能 | 基準 (o) | 較優 (+) | 極佳 (++) |
| 適用場景 | 通用計算、簡單易用 | 原型設計 (Prototyping)、小量生產 | 量產產品、追求極致效能與低功耗 |
| 產出形式 | 可執行檔 (Executable File) | 位元流檔案 (Bitstream) | 設計光罩 (Design Masks) |
| 程式語言 | C / C++ / Java / Python | Verilog / VHDL | Verilog / VHDL |
| 代表廠商 | Intel, AMD, ARM, Apple, NVIDIA | Xilinx (AMD), Altera (Intel) | TSMC (台積電), GlobalFoundries |
---
### CMOS 邏輯閘結構 (CMOS Logic Gates)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1423d5e6-080b-4106-b5c1-04cf5e147478" />

1. 邏輯規則：
  * 電晶體並聯 (Parallel)：任意一個導通，網路即導通（對應 OR 邏輯）。
  * 電晶體串聯 (Series)：所有電晶體皆導通，網路才導通（對應 AND 邏輯）。

2. 特性：pMOS 與 nMOS 互補，在靜態時絕不同時導通，因此靜態功耗極低，且預設輸出為反相特性（如 NOT, NAND, NOR）。

3. 變型結構：Pseudo-nMOS 
<img width="186" height="193" alt="image" src="https://github.com/user-attachments/assets/e18859f7-16e6-4e07-8009-ee0036ad1335" />

* 為了減少晶片面積與電晶體數量，將上拉網路替換為單一常開的弱 pMOS（Weak pMOS）：
	* 優點：N 個輸入只需 N + 1 個電晶體（標準 CMOS 需要 2N 個），大幅縮減面積與輸入電容。
	* 缺點：當輸出為邏輯 0 時，pMOS 與 nMOS 同時導通，會產生持續的靜態功耗 (Static Power)；且輸出低電位準（VOL）無法完美降至 0V，雜訊邊限較差。
---
### 功耗與能量消耗 (Power & Energy Consumption)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/aaefda82-5d66-4b78-a3d3-69955b87500c" />

1. 動態功耗 (Dynamic Power)
* 電路在訊號切換（0 <-> 1）對電容充放電時產生的功耗。

$$P_{\text{dynamic}} = C \cdot V^2 \cdot f$$

* C：電路的負載電容（包含連線與邏輯閘電容）
* V：工作電壓（降低電壓可帶來二次方的省電效果）
* f：電容充放電的切換頻率

2. 靜態功耗 (Static Power)
電路靜止未切換時，因半導體漏電流（Leakage Current）所產生的功耗。

$$P_{\text{static}} = V \cdot I_{\text{leakage}}$$

* I_leakage：漏電流（隨製程微縮而持續增加）

3. 總能量消耗 (Energy Consumption)
執行特定工作負載所消耗的總能量：

$$\text{Energy} = \text{Power} \times \text{Time}$$



[回目錄](#toc)

---
<a id="m08d14"></a>

## 2026 年 8 月 14 日

## 今日進度：
### 刷題：複習 HDLbits - Shift Registers
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L3](https://www.youtube.com/watch?v=smHJ1W7S-2Q&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=3)


## 關鍵知識/詞彙：
### 三態緩衝器應用 (Tri-State Buffer Applications)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/fa232dfd-aa1a-4202-9d05-748f060bc7bc" />

1. 應用情境與問題
* **共用匯流排問題：** 假設有一條導線（Shared Bus）同時連接 CPU 與記憶體（Memory）。
* **存取限制：** 在任何時間點，只能由 CPU **或** 記憶體其中一方將數值傳送到導線上，絕不能兩者同時傳送。
* **短路風險：** 若兩者同時輸出不同的電位（例如 CPU 輸出高電位 1，記憶體輸出低電位 0），會導致**匯流排衝突（Bus Contention）**，造成短路並損壞晶片。

2. 解決方案與運作機制
* **雙三態緩衝器架構：** 一個由 CPU 驅動，另一個由記憶體驅動。
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d9972c28-760c-4400-9959-0c0ab0646aed" />

3. 控制邏輯狀態
* **CPU 寫入至匯流排：** `GateCPU = 1`（導通），`GateMem = 0`（高阻抗 Hi-Z）。
* **記憶體讀出至匯流排：** `GateCPU = 0`（高阻抗 Hi-Z），`GateMem = 1`（導通）。
* **匯流排空閒 (Idle)：** `GateCPU = 0`，`GateMem = 0`（兩者皆為高阻抗 Hi-Z，斷開連接）。

---
### 儲存元件總覽 (Storage Elements)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/23697252-c053-49c5-b058-e22b83015878" />

| 儲存元件種類 | 速度 | 成本與結構 | 適用場景 / 用途 |
| :--- | :--- | :--- | :--- |
| **Latches & Flip-Flops** | 極快 (Very fast)，支援平行存取 | 極高 (Very expensive)，1 bit 需要數十個電晶體 | CPU 暫存器 (Registers) |
| **SRAM (Static RAM)** | 相對快 (Relatively fast) | 高 (Expensive)，1 bit 需要 6 個以上的電晶體 (6T+) | CPU 快取記憶體 (Cache, L1/L2/L3) |
| **DRAM (Dynamic RAM)** | 較慢，讀取會破壞資料（需 Refresh） | 便宜 (Cheap)，1 bit 僅需 1 電晶體 + 1 電容 (1T1C) | 主記憶體 (Main Memory / RAM) |
| **Other Storage** (Flash/HDD/Tape) | 非常慢，存取時間長 | 極便宜 (Very cheap)，具備非揮發性 (Non-volatile) | 外部與長期儲存設備 (SSD, HDD, 磁帶) |

---
### 記憶體讀取與寫入架構 (Memory Read & Write Architecture)

1. 讀取機制 (Reading from Memory)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/68bb5479-daaf-451a-af6b-176a7aa16fcc" />

* **位址解碼 (Address Decoding)：**
  * 2 個位址需要 $\log_2(2) = 1\text{ bit}$ 的位址線 (`Addr[0]`)。
  * `Addr[0] = 0` 時經由反相器選中上排（Address 0）；`Addr[0] = 1` 時選中下排（Address 1）。
* **資料輸出多工 (Data Multiplexing)：**
  * 每個儲存單元後方接一個 AND 閘作為讀取門控。
  * 同一行的兩排訊號透過 OR 閘匯合輸出，確保資料線 $D[2:0]$ 輸出正確選中的位址資料。

2. 寫入機制 (Writing to Memory)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3f1dddaf-b7b5-4fff-8a43-b42f6dbe11d4" />

* **控制訊號：**
  * `WE` (Write Enable)：寫入致能訊號。當 `WE = 1` 時允許寫入。
  * $D_i[2:0]$：準備寫入的 3-bit 輸入資料線。
* **寫入控制邏輯：**
  * 只有被選中那一排的 D-Latch Enable 端會被拉高，進而鎖存 $D_i[2:0]$ 的新資料。

3. 讀寫模式對照
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4cdb4a99-89f0-4198-9e28-dba326f292b6" />

| 操作模式 | WE | Addr[0] | 運作行為 |
| :--- | :---: | :---: | :--- |
| **純讀取 (Read)** | `0` | `0` 或 `1` | 寫入控制 AND 閘皆為 0，鎖存器保持舊資料。右側依 `Addr[0]` 輸出位址資料至 $D[2:0]$。 |
| **寫入 Address 0** | `1` | `0` | 上排寫入 AND 閘輸出 1，將 $D_i[2:0]$ 鎖存至上排。 |
| **寫入 Address 1** | `1` | `1` | 下排寫入 AND 閘輸出 1，將 $D_i[2:0]$ 鎖存至下排。 |

---
### FPGA 中的尋找表 (Lookup Tables / LUTs)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/dbf03ba4-8413-4ae0-b0b5-5448c4764bd2" />


* **概念：** LUT 本質上是一組 SRAM 記憶體，事先載入邏輯運算的真值表 (Truth Table)，用以實現可程式化／可重新組態邏輯 (Reconfigurable Logic)。
* **多功能拆分 (Resource Utilization)：**
  較大的 LUT（例如 4-Input LUT）可透過多工器 (MUX) 與訊號路由，靈活分割成多個獨立的低輸入邏輯元件（如拆成 3-Input 的 LE 1 與 2-Input 的 LE 2），藉此提高硬體利用率。

---
### 有限狀態機 (Finite State Machines, FSM)

1. 什麼是 FSM？
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/37a0d202-56fc-424e-b1ae-c1a10f61856e" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/64806188-f996-4395-ba98-e0d8f69ffac3" />


* **離散時間模型：** 一個用來表示具有狀態之系統（Stateful System）的離散時間抽象模型。
* **狀態 (State)：** 代表系統在特定時間點所有相關要素的靜態快照 (Snapshot)。
* **應用範例：** 序列密碼鎖、紅綠燈、電梯、風扇轉速控制、微處理器控制器。

2. 案例解析：序列密碼鎖 (Sequential Lock)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/040a0b47-c30f-405f-9309-b318fd335e64" />

* **開鎖密碼序列：** `R13 -> L22 -> R3`
* **狀態定義：**
  * **State A (Initial Locked)：** 初始鎖定狀態。
  * **State B (Completed R13)：** 已正確完成第一步 `R13`。
  * **State C (Completed R13-L22)：** 已正確完成前兩步 `R13-L22`。
  * **State D (Unlocked)：** 成功開鎖。
* **容錯機制：** 若輸入非預期之指令，系統會歸零重置回 State A。

3. FSM 的五大理論要素
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/af9683c6-ea5d-422f-84b2-27ee18c18077" />

* 有限數量的**狀態 (States)**
* 有限數量的**外部輸入 (External Inputs)**
* 有限數量的**外部輸出 (External Outputs)**
* 明確定義的**狀態轉移規則 (State Transitions)**
* 明確定義的**輸出決定規則 (Output Specification)**

4. FSM 的硬體架構與分工
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4d10a739-c84a-4026-97e1-d858d3f55fde" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8148bcd0-364d-4546-bf37-4714bd4c2297" />

* **次狀態邏輯 (Next State Logic)：** 組合邏輯電路 (CL)。根據當前輸入與當前狀態，即時計算出下一個狀態 ($S'$)。
* **狀態暫存器 (State Register)：** 時序邏輯電路 (SL)。利用 Flip-Flops 在每個時脈邊緣（Clock Edge）將下一個狀態鎖存為當前狀態 ($S$)。
* **輸出邏輯 (Output Logic)：** 組合邏輯電路 (CL)。根據當前狀態（或包含輸入）產生對應的外部輸出訊號。


[回目錄](#toc)

---
<a id="m08d18"></a>

## 2026 年 8 月 18 日

## 今日進度：
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L4](https://www.youtube.com/watch?v=MHlj1bARKPw&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=5)


## 關鍵知識/詞彙：

### FSM 基本概念與分類
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9cc1c2f7-2653-469f-a541-a5baf550824d" />

* **基本運作**：下一個狀態 (Next State) 由「當前狀態 (Current State)」與「輸入 (Inputs)」共同決定。
* **分類方式**：有限狀態機依據**輸出邏輯 (Output Logic)** 的決定方式分為兩類：
  * **Moore FSM**：輸出僅取決於當前狀態 (Current State)。
  * **Mealy FSM**：輸出同時取決於當前狀態 (Current State) 與輸入 (Inputs)。

---

### FSM 狀態編碼 (State Encoding)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/bfcb4697-90e0-4385-bfc6-10c901b72d3f" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ef9cff2c-3afb-42ca-bbda-b78b1fe9e8e8" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/30a0d97f-0942-4574-a491-34ed3e5391b0" />


* 狀態位元編碼主要有三種常見策略，各自具備不同的 Trade-offs ：

| 編碼策略 | 位元數與規則 | 特性與極值優化 | 範例編碼 (以 4 狀態號誌為例) |
| --- | --- | --- | --- |
| **Binary Encoding (Full Encoding)** | 使用最小可能位元數，即 log2(num_states) 個位元。 | **極小化** Flip-Flops 數量，但不一定能簡化輸出或次狀態邏輯。 | `00`, `01`, `10`, `11` |
| **One-Hot Encoding** | 每個位元代表一個狀態，使用 num_states 個位元，且任意狀態下恰好只有 1 個位元為高電位 ("hot")。 | **極大化** Flip-Flops 數量，**極小化** 次狀態邏輯，設計流程最簡單且高度自動化。 | `0001`, `0010`, `0100`, `1000` |
| **Output Encoding** | 輸出直接包含於狀態編碼中。例如 3 個燈號輸出即用 3 位元表示，Bit0 為綠燈、Bit1 為黃燈、Bit2 為紅燈。 | **極小化** 輸出邏輯，但**僅適用於 Moore FSM**（因其輸出純粹為狀態的函數）。 | `001`, `010`, `100`, `110` |

* **設計原則**：設計者必須在給定的硬體限制條件下，仔細選擇編碼方案以達到設計的最佳化。

---

### FSM 設計流程 (FSM Design Procedure)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a8bb5324-233c-4a6e-a730-de3e41021ddb" />


1. **確定所有可能狀態**：列出該機器所有可能的狀態。
   
2. **建立狀態轉移圖 (State Transition Diagram)**：
  * 通常從文字描述轉化而成。
  * 須確定每個狀態的輸入與輸出，並釐清狀態轉移的條件與路徑
    
3. **設計實作方法**：
  * 從定義**重置狀態 (Reset State)** 開始，這是理想的起點。
  * 逐步加入轉移條件 (Transitions) 與新狀態 (States)。
  * 選擇**良好且具意義的狀態名稱**非常重要。
    
4. **FSM 與軟體程式設計之對比**：
  * 建構 FSM 類似於編寫程式，但兩者並不等同。
  * FSM 具有類似包含條件判斷與 goto 語句的順序控制流程 (Control-Flow)。
  * if-then-else 結構由一個或多個輸入控制。
  * 輸出由狀態或輸入控制。
  * 在實際硬體中，系統通常同時運作許多併發 (Concurrent) 的 FSM。
    
5. **本質定義**：FSM 是一個具狀態系統的離散時間模型 (A discrete-time model of a stateful system)。

### 什麼是 FPGA (What is an FPGA?)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d856fb4d-d9e5-4dfa-96dc-0df6f66df538" />

* **全稱**：Field Programmable Gate Array（現場可程式化邏輯閘陣列）。
* **核心定義**：FPGA 是一種可透過**軟體重新組態 (software-reconfigurable)** 的硬體基底。
* **三大可重組要素**：
  * **可重組功能 (Reconfigurable functions)**：自訂內部邏輯運算。
  * **可重組互連線路 (Reconfigurable interconnection of functions)**：自訂內部模組間的連接關係。
  * **可重組輸入/輸出 (Reconfigurable input/output IO)**：自訂外部腳位與介面規格。

---

### FPGA 高階架構總覽 (High-Level Overview)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/56d41acb-42a9-4d2d-a669-32264b820c48" />

* **四大核心組成要素**：
  * **邏輯區塊 (Logic Blocks)**：負責執行電路的邏輯運算。
  * **開關區塊 (Switch Blocks)**：控制不同路徑之間的切換與導通。
  * **互連線路 (Interconnects)**：分佈於網格間，連接各個區塊的訊號導線。
  * **輸入/輸出區塊 (I/O Blocks)**：排列於晶片外圍，負責與外部硬體設備對接。
* **運作機制**：透過**配置 (Configure)** 邏輯區塊、連接線路與 I/O 區塊，以構建出目標硬體電路，並將程式映射 (Map) 至這些硬體電路上運作。

---

### FPGA 內部架構細節 (FPGA Architecture)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b42a8abd-cb53-4ca3-b40c-0724761db75a" />

* **兩大主要建構區塊 (Main Building Blocks)**：
  * **尋找表 (Look-Up Table, LUT)**：用於實作任意組合邏輯功能。
  * **開關 (Switches)**：用於實現可程式化的電路路由與訊號切換。
* **內部邏輯單元結構**：
  * **配置記憶體 (Configuration Memory)**：儲存 LUT 的真值表資料與開關控制位元。
  * **觸發器 (Flip-Flop)**：配合 LUT 輸出，提供時序邏輯（Sequential Logic）暫存功能。
  * **架構分工**：整體資源分為負責實際電路運作的「動作邏輯 (Action logic)」與儲存組態設定的「配置記憶體 (Configuration memory)」。



[回目錄](#toc)

---
<a id="m08d19"></a>

## 2026 年 8 月 19 日

## 今日進度：
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L5](https://www.youtube.com/watch?v=3Sqt0GIFPbc&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=7)


## 關鍵知識/詞彙：
### 電路設計的權衡 (Circuit Design Tradeoffs)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f308f71d-cb4f-437f-b081-5d5eca416a52" />

數位電路設計需要平衡以下四個核心面向：

* **面積 (Area)**：晶片電路面積直接決定硬體的成本 (Cost)。
* **速度與吞吐量 (Speed / Throughput)**：追求更快、處理能力更強的電路執行效能。
* **功耗與能量 (Power / Energy)**：
  * 行動裝置受限於有限的電源供應。
  * 高效能裝置的散熱功率密度可能超過 100 W/cm²。
* **設計時間 (Design Time)**：工程師的時間與人力成本高昂，且市場競爭不允許過長的開發週期。

---

### HDL 的主要實作風格 (Two Main Styles of HDL Implementation)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f2fd7414-977c-4f4d-b80e-926685b3700c" />

* **結構化描述 (Structural / Gate-Level)**：
  * 模組內部包含閘級 (Gate-Level) 的電路描述。
  * 詳細定義模組與模組之間的互連方式。
  * 透過模組實體化 (Instances) 與導線連接，建構出階層化 (Hierarchy) 的邏輯閘結構。
* **行為級描述 (Behavioral)**：
  * 模組內部包含電路功能的邏輯與算術運算描述。
  * 抽象化程度高於閘級 (Gate-Level)。
  * 一種行為級描述可經由工具合成為多種不同的閘級硬體實作。
* **實務應用**：大多數實際的電路設計皆為兩者的混合使用。

---

### Verilog 數字表示法 (Number Representation in Verilog)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/14c36012-a3bb-40c2-9f19-856192869466" />

---

### HDL 程式碼處理流程 (Synthesis & Simulation)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/bf4fa34a-5ae2-4b87-9671-765a80d498d7" />

1. 硬體合成 (Hardware Synthesis)
* **定義**：現代開發工具能將可合成的 (Synthesizable) HDL 程式碼映射至低階元件庫 (Cell Libraries)，產生由邏輯閘與導線組成的網表 (Netlist)。
* **限制**：工具會進行多項最佳化，但**無法保證**得到絕對最佳解（主因是佈線與佈局 Placement and Routing 演算法的運算複雜度極高）。
* **最佳實踐**：設計師需以易於合成 (Nice-to-synthesize) 的風格撰寫 HDL 程式碼。

2. 電路模擬 (Simulation)
* **定義**：可在無需實際製造晶片的情況下，驗證電路的功能與行為。
* **適用性**：模擬器可支援結構化 (Structural) 或行為級 (Behavioral) 的 HDL 描述。
* **重要性**：是進行功能驗證 (Functional Verification) 與時序驗證 (Timing Verification) 不可或缺的步驟。

---

### `always` 區塊與組合邏輯 (Combinational `always` Block)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/539412ed-160f-4c54-b489-acb955d1eb9a" />

* **關鍵概念**：`always` 區塊**不必然**代表具備記憶功能的時序電路 (Flip-Flops / Latches)。
* **組合邏輯條件**：
  * 敏感列表 (Sensitivity List) 包含所有輸入訊號。
  * 在所有條件分支 (如 `if...else`) 中，輸出訊號皆有被明確指派數值。
* **範例分析**：
  ```verilog
  always @ (inv, data)
      if (inv) result <= ~data;
      else     result <= data;
  ```
  
* 當 inv 或 data 改變時即觸發運算；因為包含完整 else 分支，此段描述會合成為純組合邏輯電路 (Combinational Logic, no memory)。

### 阻塞與非阻塞賦值 (Blocking vs. Non-blocking Assignments)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6d4c244c-e82c-4f55-8459-e9beef4f8d7f" />

| 比較項目 | 非阻塞賦值 (Non-blocking) | 阻塞賦值 (Blocking) |
| :--- | :--- | :--- |
| **運算子 (Syntax)** | `<=` | `=` |
| **執行機制** | 區塊內所有賦值會在**區塊結束時同時更新**（平行處理） | 每個賦值會**立即生效**，完成後才執行下一行（順序執行） |
| **控制流程** | 不會阻塞 (Not-blocked) 後續程式碼評估 | 會阻塞 (Blocks) 後續程式碼的執行 |
| **行為特性** | 呈現硬體並列運作的真實物理特性 | 行為類似傳統順序式程式語言 (如 C / Python) |
| **適用邏輯** | **時序邏輯 (Sequential Logic)** | **組合邏輯 (Combinational Logic)** |

* Design Rules
	* 時序邏輯 (Sequential Logic)：描述觸發器 (Flip-Flops) 或時脈邊緣驅動電路（如 always @(posedge clk)）時，一律使用非阻塞賦值 (<=)。
	* 組合邏輯 (Combinational Logic)：描述純組合電路的 always 區塊（如 always @(*)）時，一律使用阻塞賦值 (=)。
	* 禁止混用：切勿在同一個 always 區塊中混合使用 = 與 <=，以免產生模擬與合成不一致 (Simulation/Synthesis Mismatch) 的問題。
---


[回目錄](#toc)

---
<a id="m08d20"></a>

## 2026 年 8 月 20 日

## 今日進度：

### 刷題：複習 HDLbits - Shift Registers

### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L5](https://www.youtube.com/watch?v=DBsDuQwpPsI&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=8)


## 關鍵知識/詞彙：
### 電路延遲與其變異 (Circuit Delay and Its Variation)
1. 延遲的成因與影響因素
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/54a2cf6a-f928-4f60-86a2-122ce31f2911" />

* **根本成因**：
  * 電路中存在的**電容 (Capacitance)** 與 **電阻 (Resistance)**。
  * **光速的有限性 (Finite speed of light)**：在奈秒 (ns) 尺度下，光速傳播其實並不夠快。
    
* **影響延遲的變因**：
  * **訊號轉折方向**：上升沿（ $0 \rightarrow 1$ ）與下降沿（ $1 \rightarrow 0$ ）的轉換時間不同。
  * **輸入路徑差異**：不同的輸入端經過的邏輯閘數量與路徑長度不同。
  * **環境變化**：如運作溫度的改變。
  * **元件老化 (Aging)**：晶片長期使用後的特性衰退。
    
* **結論**：從輸入到輸出，電路呈現的是一個**可能延遲的範圍 (Range of delays)**，而非固定單一值。

---

2. 延遲類型定義： $t_{cd}$ 與 $t_{pd}$
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/990add3b-6a1e-44f5-9e08-7681ac67519d" />

* **污染延遲 (Contamination delay, $t_{cd}$ )**：輸入發生變化後，輸出 $Y$ **開始產生改變**所需的最短時間。
* **傳播延遲 (Propagation delay, $t_{pd}$ )**：輸入發生變化後，輸出 $Y$ **完成改變並達到穩定狀態**所需的最長時間。
* **時序圖表示**：時序圖中的交叉斜線網格 (Cross-hatching) 區域，代表輸出值目前處於不穩定的過渡狀態。
---

3. 最長與最短延遲路徑計算 (Critical & Short Path)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/37da23ef-1f5a-4064-83e8-1f90619c4690" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d1f34507-ae9f-4cd1-a623-d6347d9cfac8" />

* 關鍵路徑 / 最長路徑 (Critical / Longest Path)
	* **傳遞路徑**：輸入 $A \rightarrow \text{AND1} \rightarrow n1 \rightarrow \text{OR} \rightarrow n2 \rightarrow \text{AND2} \rightarrow Y$。
	* **計算公式**： $$t_{pd} = 2 \cdot t_{pd\_AND} + t_{pd\_OR}$$

* 最短路徑 (Shortest Path)
	* **傳遞路徑**：輸入 $D \rightarrow \text{AND2} \rightarrow Y$。
	* **計算公式**： $$t_{cd} = t_{cd\_AND}$$

---

4. 實體元件延遲實例 (74HC00 NAND Gate)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/dfed58df-25c1-47db-9d33-7c9341b4682d" />

* 實體晶片的傳播延遲時間極度依賴於**工作電壓 (Voltage)** 與 **環境溫度 (Temperature)**：

---

5. 4:1 多工器 (Multiplexer) 架構與延遲比較
<img width="584" height="367" alt="image" src="https://github.com/user-attachments/assets/8695f5d0-6f23-4f8e-90d0-976fda2fc6dd" />

* 兩階邏輯 (Two-level Logic) vs. 三態邏輯 (Tristate Logic)

	* **兩階邏輯架構**：
  		* **選擇訊號延遲**： $t_{pd\_sy} = t_{pd\_INV} + t_{pd\_AND3} + t_{pd\_OR4} = 30\text{ ps} + 80\text{ ps} + 90\text{ ps} = \mathbf{200\text{ ps}}$
  		* **資料訊號延遲**： $t_{pd\_dy} = t_{pd\_AND3} + t_{pd\_OR4} = \mathbf{170\text{ ps}}$
	* **三態邏輯架構**：
  		* **選擇訊號延遲**： $t_{pd\_sy} = t_{pd\_INV} + t_{pd\_AND2} + t_{pd\_TRI\_SY} = 30\text{ ps} + 60\text{ ps} + 35\text{ ps} = \mathbf{125\text{ ps}}$
  		* **資料訊號延遲**： $t_{pd\_dy} = t_{pd\_TRI\_AY} = \mathbf{50\text{ ps}}$

### 階層式 2:1 多工器串接 (Hierarchical 2:1 Muxes)
<img width="241" height="286" alt="image" src="https://github.com/user-attachments/assets/90d66e30-3dc4-476f-a90c-50332a0b6e01" />

使用三個 2:1 多工器模組組合出 4:1 多工器：

* **選擇訊號 $S_0$ 延遲**： $$t_{pd\_s0y} = t_{pd\_TRLSY} + t_{pd\_TRI\_AY} = 85\text{ ns}$$
  
* **資料訊號 $D$ 延遲**： $$t_{pd\_dy} = 2 \cdot t_{pd\_TRI\_AY} = 100\text{ ns}$$

---
### 電路毛刺與訊號突波 (Glitches)

1. 定義與成因
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a7609aac-2fda-4226-8e6a-f79881438767" />

* **定義**：單一輸入訊號的轉折（Transition），導致輸出端產生多次不必要的過渡轉折（例如 $1 \rightarrow 0 \rightarrow 1$ ）。
* **成因**：電路中同時存在**快路徑 (Fast path)** 與 **慢路徑 (Slow path)**。由於傳遞路徑上的邏輯閘數量不同或延遲不均，造成訊號抵達時間不一致。
* **範例分析**：當輸入 $B$ 發生 $1 \rightarrow 0$ 轉折時，經由 2 個邏輯閘的快路徑與經由 3 個邏輯閘的慢路徑產生時間差，導致輸出 $Y$ 短暫掉至 $0$ 後又升回 $1$（即出現 $1 \rightarrow 0 \rightarrow 1$ 的 Glitch）。

---

2. 利用卡諾圖 (K-Maps) 消除毛刺
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/554489af-9de4-42fb-988f-b0a7040e093d" />

* **解決機制**：在卡諾圖中加入**共識項 (Consensus Term)**，填補相鄰主要隱項 (Prime Implicants) 之間的過渡邊界。
* **邏輯推導**：
  * **原始表示式**（存在毛刺）： $$Y = \bar{A}\bar{B} + BC$$
  * **加入共識項後**（消除毛刺）： $$Y = \bar{A}\bar{B} + BC + \mathbf{\bar{A}C}$$
* **效果**：新增的共識項 $\bar{A}C$ **不依賴變數 $B$**。當變數 $B$ 發生轉折時， $\bar{A}C$ 項能持續保持輸出為 $1$，從而完全消除毛刺。

---

3. 實務設計權衡 (Design Trade-offs)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1a8e05fc-c6b7-4ec4-ab80-b55ccbe30c77" />

#### 消除毛刺的代價
* **晶片面積增加 (More Area)**：需要額外的邏輯閘來實作共識項。
* **功耗上升 (More Power)**：更多的電路邏輯帶來更高功耗。
* **開發成本增加 (More Design Effort)**：額外的設計與驗證工時。

#### 是否總是需要消除毛刺？
* **不需要**。無論過渡期間是否發生毛刺，電路最終保證會收斂 (Converge) 至正確的穩定狀態值。
* **應用場景判斷**：
  * 若系統僅關注**長期穩態輸出 (Long-term Steady State)**（如同步時序電路在 Clock Edge 採樣），毛刺通常可被忽略。
  * 由設計師根據應用需求決定（例如非同步控制、時脈驅動或重置訊號等敏感路徑才需特別消除毛刺）。
---
### 時序邏輯電路時序約束 (Sequential Circuit Timing Constraints)

1. D 觸發器 (D Flip-Flop) 輸入時序限制
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/fc10874b-9065-4612-a891-50510f8fa18b" />

為了確保 D 觸發器能正確採樣資料，輸入訊號 $D$ 在時脈有效邊緣 (Active Clock Edge) 採樣時必須保持穩定。

* **建立時間 (Setup Time, $t_{\text{setup}}$ )**：資料訊號在時脈邊緣**到達前**，必須維持穩定的最短時間。
* **保持時間 (Hold Time, $t_{\text{hold}}$ )**：資料訊號在時脈邊緣**到達後**，必須維持穩定的最短時間。
* **孔徑時間 (Aperture Time, $t_{\text{a}}$ )**：資料必須保持絕對穩定的總時間視窗，定義為： $$t_{\text{a}} = t_{\text{setup}} + t_{\text{hold}}$$

---

2. 時序電路運作條件與違規 (Timing Violations)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5d581f88-56d7-40e1-8064-2e3f95675ad2" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/303ef8d6-884a-4fff-b93e-e593df1b3180" />

在相鄰兩個觸發器（例如 $R1 \rightarrow \text{組合邏輯 } (CL) \rightarrow R2$ ）之間的資料傳輸中：

* **組合邏輯過慢 (Too Slow)**：導致資料無法及時到達 $R2$，引發 ** $t_{\text{setup}}$ 違規 (Setup Violation) **。
* **組合邏輯過快 (Too Fast)**：新資料過早到達 $R2$，覆蓋掉剛採樣的舊資料，引發 ** $t_{\text{hold}}$ 違規 (Hold Violation) **。

---

3. 建立時間約束 (Setup Time Constraint)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6fe2e667-91e3-4e58-bb70-5e9eeef3abf9" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ef642ed0-e4d4-4532-9c63-32883d44dbc2" />

* **核心概念**：取決於從 $R1$ 到 $R2$ 的**最長延遲路徑（關鍵路徑 Critical Path）**。
* **約束公式**： $$T_{\text{c}} > t_{\text{pcq}} + t_{\text{pd}} + t_{\text{setup}}$$
  *(其中 $T_{\text{c}}$ 為時脈週期， $t_{\text{pcq}}$ 為觸發器傳播延遲， $t_{\text{pd}}$ 為組合邏輯傳播延遲)*
* **效能影響**：
  * 關鍵路徑決定了系統的最短時脈週期 $T_{\text{c}}$ 與最高工作頻率 $f_{\text{max}} = 1 / T_{\text{c}}$ 。
  * 若關鍵路徑過長，整體設計將被迫在較低頻率下運作。
  * **定序開銷 (Sequencing Overhead)**： $t_{\text{pcq}} + t_{\text{setup}}$ 屬於每個週期中被浪費的時間開銷，僅有 $t_{\text{pd}}$ 是進行有效邏輯運算的時間。

---

4. 保持時間約束 (Hold Time Constraint)
<img width="958" height="719" alt="image" src="https://github.com/user-attachments/assets/4bfc41dc-890e-4a13-87f9-ce027df20305" />

* **核心概念**：取決於從 $R1$ 到 $R2$ 的**最短延遲路徑 (Shortest Path)**。
* **約束公式**： $$t_{\text{ccq}} + t_{\text{cd}} > t_{\text{hold}} \implies t_{\text{cd}} > t_{\text{hold}} - t_{\text{ccq}}$$
  *(其中  $t_{\text{ccq}}$  為觸發器污染延遲，  $t_{\text{cd}}$  為組合邏輯污染延遲)*
* **重要特性**：
  * **與時脈週期 $T_{\text{c}}$ 完全無關**！調慢時脈頻率無法解決 Hold Violation。
  * 晶片製造完成後若發生 $t_{\text{hold}}$ 違規極難修復，必須直接修改電路佈局（例如插入延遲 Buffer）。

---

5. 時序參數總結 (Timing Summary)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b92f3931-7a22-4f33-9ba9-25d01dc68042" />

| 符號 | 完整名稱 | 定義與說明 |
| :--- | :--- | :--- |
| ** $t_{\text{ccq}} / t_{\text{pcq}}$ ** | Clock-to-Q Delay | 時脈邊緣觸發後，觸發器輸出端 Q 開始改變 ( $t_{\text{ccq}}$ ) 或達到穩定改變 ( $t_{\text{pcq}}$ ) 的延遲。 |
| ** $t_{\text{cd}} / t_{\text{pd}}$ ** | Logic Delay | 組合邏輯電路的污染延遲 ( $t_{\text{cd}}$ ) 與傳播延遲 ( $t_{\text{pd}}$ )。 |
| ** $t_{\text{setup}}$ ** | Setup Time | 觸發器輸入端在時脈邊緣**前**必須保持穩定的最短時間。 |
| ** $t_{\text{hold}}$ ** | Hold Time | 觸發器輸入端在時脈邊緣**後**必須保持穩定的最短時間。 |
| ** $T_{\text{c}}$ ** | Clock Period | 時脈訊號的週期時間。 |
---
### 時脈偏移與時脈網路 (Clock Skew and Clock Network)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4761e2a0-c687-47ee-a610-74b7a62dd5ab" />

1. 時脈偏移 (Clock Skew) 的影響

* **實質效應**：時脈偏移 (Clock Skew) 會同時**增加**系統實務上所需的 $t_{\text{setup}}$ 與 $t_{\text{hold}}$ 裕度。
* **定序開銷增加 (Increased Sequencing Overhead)**：
  * Skew 相當於額外消耗了時脈週期中的可用時間。
  * 導致每個時脈週期內，能用來進行有效邏輯運算 (Useful Work) 的時間變得更少。

---

2. 時脈網路設計目標 (Clock Network Goals)

* **最小化 Skew**：設計師必須盡可能將全晶片內部的時脈偏移降至最低。
* **核心目標**：確保時脈訊號 (Clock) 能在**幾乎相同的時間**抵達晶片上各個觸發器的時脈輸入端。
* **解決方案**：需要在整個晶片佈局中規劃並建構智慧型的「**時脈網路 (Clock Network)**」。

---
### 時脈網路分配架構 (Clock Network Architectures)

為了消除跨區延遲差異，晶片設計中會採用不同的時脈分配結構：

* **時脈樹 (Clock Tree)**：透過階層式的驅動器 (Drivers) 進行對稱分枝，平衡各路徑的傳播延遲。
* **跨接網絡 (Crosslink / Spine)**：在樹狀結構的中間層加入跨接線，強化不同區域間時脈的同相度。
* **時脈網格 (Clock Mesh / Grid)**：建立全域 (Global) 與局部 (Local) 的網格狀導線，雖然功耗較高且佔用面積，但能提供極佳的抗變異能力與最低的 Skew。
---
### 自動檢查測試平台與測試向量 (Self-Checking Testbench & Testvectors)

1. 基礎自動檢查測試平台 (Self-Checking Testbench)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3e232f38-d27c-4867-9f77-2cc91569425c" />

* **優點 (Pros)**
  * **設計簡單**：結構直覺且易於撰寫。
  * **方便測試特定情境**：能輕易驗證少數特定輸入（例如 Corner Cases）。
  * **自動報錯**：只要發生錯誤，模擬器會自動印出訊息 (`Simulator will print whenever an error occurs`)。

* **缺點 (Cons)**
  * **缺乏擴充性**：無法有效擴展至數百萬個測試用例。
  * **硬編碼值 (Hardcoded Values) 易生錯**：
    * 寫測試平台出錯的機率與寫實際電路程式碼一樣高。
    * 發生錯誤時，難以釐清問題是在測試平台還是在待測物 (DUT, Device Under Test)。
---

2. 使用測試向量的測試平台 (Testbench using Testvectors)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/983a4ee4-5022-43f9-a483-f3b98a0ec7f9" />

* **測試向量檔案 (Testvector File)**
  * **定義**：包含輸入與預期輸出對應關係的文字列表。
  * **產生方式**：可手動編寫，或利用已驗證且較簡單的「黃金模型 (Golden Model)」自動產生。
---

3. 測試向量測試平台設計機制 (Testbench with Testvectors Design)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5b9c6364-5e2a-4ff6-9a15-0271b6215388" />

* **時脈訊號 (Clock Signal) 的作用**
  * 用於指定輸入與讀取輸出，每個時脈週期 (Clock Cycle) 測試一組測試向量。
  * **上升沿 (Rising Edge)**：施加輸入訊號 (Apply input)。
  * **下降沿 (Falling Edge)**：檢查輸出結果 (Check outputs)。

* **注意事項**
  * **隔離作用**：時脈訊號僅用來在時序上分隔「輸入」與「輸出」，以便在波形圖中進行觀察。
  * **非實體時序驗證**：此處的時脈**不用於**檢查實體電路時序（如 $t_{\text{setup}}$ 與 $t_{\text{hold}}$ ）。

---

4. 測試向量自動檢查機制之優缺點 (Pros & Cons)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8fbff339-cff6-4035-90b8-faece1b0ad09" />

| 類別 | 特性與說明 |
| :--- | :--- |
| **優點 (Pros)** | • **維持易用性**：依然易於設計且適合測試 Corner Cases。<br>• **自動報錯**：錯誤發生時模擬器會自動印出訊息。<br>• **不需修改硬編碼**：執行不同測試時，不需要修改程式碼中的硬編碼值，只需更換測試向量檔。 |
| **缺點 (Cons)** | • **品質依賴**：若測試向量來源不準確，容易產生錯誤 (Error-prone)。<br>• **受限於檔案與記憶體**：雖然擴充性較高，但仍受限於檔案讀取與記憶體容量；若待測組合邏輯路徑數量極大，可能無法全數載入記憶體。 |
---
### 滿足時序約束與設計原則 (Meeting Timing Constraints & Design Principles)

1. 滿足時序約束的實務方法 (Meeting Timing Constraints)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/000f1ef8-f268-4b2e-903e-6b7313844b22" />

* **手動與疊代過程 (Manual & Iterative Process)**
  * 滿足嚴格的時序約束（例如高效能設計）通常是一個極其繁瑣 (Tedious) 的手動疊代過程。

* **工具層面與參數調整 (Synthesis / Place-and-Route Options)**
  * **更換隨機種子 (Random Seeds)**：嘗試不同的隨機種子重新進行合成與佈局繞線。
  * **手動提供引導 (Manual Hints)**：為佈局繞線工具提供手動優化提示。

* **手動優化問題路徑 (Manually Optimize Problem Paths)**
  * **簡化複雜邏輯 (Simplify Complicated Logic)**：重構邏輯架構以縮短級數。
  * **拆分過長組合邏輯路徑 (Split Long Combinational Logic Paths)**：透過插入暫存器進行流水線化 (Pipelining)。
  * **修復 $t_{\text{hold}}$ 違規**：藉由加入**更多**邏輯或延遲緩衝器 (Buffer) 來修復。

---
2. 時序設計三大核心原則 (Timing Design Principles)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0a6459b6-e07a-4853-ac48-f3fbe91556b0" />

* **基本概念**
  * 時脈週期時間 (Clock Cycle Time) 取決於系統在不違反時序約束的前提下所能容忍的最大邏輯延遲。

* **良好設計的三大原則 (Good Design Principles)**

| 設計原則 | 核心內容與策略 | 效益與目標 |
| :--- | :--- | :--- |
| **關鍵路徑設計<br>(Critical Path Design)** | 極小化最大邏輯延遲 (Minimize maximum logic delay)。 | **極大化整體效能 (Maximizes Performance)** |
| **平衡設計<br>(Balanced Design)** | 平衡系統中各個區域（即不同 Flip-Flop 對之間）的最大邏輯延遲。 | **消除效能瓶頸並極小化浪費的時間 (No Bottlenecks + Minimizes Wasted Time)** |
| **常態優化設計<br>(Bread and Butter Design)** | 優先優化最常見的執行情境 (Optimize for Common Case)，同時確保非常態情境不會拖垮整體設計。 | **極大化真實應用場景下的效能 (Maximizes Performance for Realistic Cases)** |




[回目錄](#toc)

---
<a id="m08d21"></a>

## 2026 年 8 月 21 日

## 今日進度：

### 刷題：複習 HDLBits 7/3 - 8/20 進度；資料：複習7/3 - 8/20 內容


## 關鍵知識/詞彙：
### 為什麼使用緩衝區可以提高驅動能力？
<img width="907" height="645" alt="image" src="https://github.com/user-attachments/assets/3abe54a7-e009-46b9-8771-f2462fad8bdb" />
<img width="900" height="900" alt="image" src="https://github.com/user-attachments/assets/dcc22333-ee0a-4a11-8a97-e586cc1f67d8" />
<img width="802" height="165" alt="image" src="https://github.com/user-attachments/assets/80af12f4-8b6d-43d5-a5e3-f5f2f9a98088" />

### clock gating 類別
<img width="763" height="739" alt="image" src="https://github.com/user-attachments/assets/c1a958aa-fc66-4423-a282-efcbadbebc82" />
<img width="771" height="728" alt="image" src="https://github.com/user-attachments/assets/383718ac-cd4e-4481-8fd6-66306bffdc23" />
<img width="788" height="664" alt="image" src="https://github.com/user-attachments/assets/e6d035d6-d2c5-4abb-b569-53728b46015c" />
<img width="785" height="356" alt="image" src="https://github.com/user-attachments/assets/2b10ca1e-80bc-43f7-a9cb-e592a5817cbf" />
<img width="769" height="456" alt="image" src="https://github.com/user-attachments/assets/c71d17d8-a172-4392-9e98-7eaedc576cc1" />


[回目錄](#toc)

---
<a id="m09d01"></a>

## 2026 年 9 月 1 日

## 今日進度：

### 刷題：複習 HDLBits 7/3 - 8/21 進度

### 資料：複習7/3 - 8/21 內容

## 關鍵知識/詞彙：
### 靜態功耗 vs. 動態功耗 (Static vs. Dynamic Power)
### 1. 核心差異對比表

| 比較項目 | 動態功耗 (Dynamic Power) | 靜態功耗 (Static Power) |
| :--- | :--- | :--- |
| **核心定義** | 電路觸發**邏輯切換 ($0 \leftrightarrow 1$)** 時所消耗的功率 | 晶片通電後**怠速待機 (Idle)** 時產生的漏電功率 |
| **物理來源** | 寄生電容充放電 (Switching) + 晶體管短路瞬間電流 | 電晶體內部的物理**漏電流 (Leakage Current)** |
| **主要影響因子** | 工作頻率 ($f$)、工作電壓 ($V_{DD}$)、邏輯切換率 ($\alpha$) | 製程節點 (奈米數越小越嚴重)、運作溫度、工作電壓 ($V_{DD}$) |
| **控制公式** | $P_{dynamic} = \alpha \cdot C_L \cdot V_{DD}^2 \cdot f$ | $P_{static} = V_{DD} \cdot I_{leak}$ |
| **主流優化技術** | **Clock Gating** (時脈門控)、DVFS (動態調壓調頻) | **Power Gating** (電源門控)、Multi-VT (多門檻電壓) |

---

### 2. 物理機制拆解

#### 1. 動態功耗 (Dynamic Power)
電路在 Signal Switch 時產生的功耗，由兩部分組成：
* **充放電功耗 (Switching Power)**：負載電容 $C_L$ 在高低電位轉移時進行充放電所消耗的能量。
* **短路功耗 (Short-Circuit Power)**：CMOS 反相器在狀態切換瞬間，PMOS 與 NMOS 會短暫同時導通，產生對地的瞬間短路電流。

$$P_{dynamic} = \alpha \cdot C_L \cdot V_{DD}^2 \cdot f + V_{DD} \cdot I_{sc}$$

#### 2. 靜態功耗 (Static Power)
只要晶片處於通電狀態，即使完全沒有 Clock 切換，元件內部發生的微觀漏電：
* **次臨限漏電 (Subthreshold Leakage)**：電晶體關閉（$V_{gs} < V_{th}$）後，汲極（Drain）與源極（Source）之間依然殘留微小電流。
* **閘極漏電 (Gate Leakage)**：先進製程下閘極絕緣層極薄，產生的量子穿隧效應電流。

$$P_{static} = V_{DD} \cdot I_{leak}$$

---

### 3. 低功耗設計對策 (Low-Power Design Strategies)

* **動態功耗降解方案**
  * **Clock Gating**：在暫存器 Idle 或運算區塊無新資料時，關閉其 Clock 樹進給，將切換機率 $\alpha$ 降為 0。
  * **DVFS (Dynamic Voltage and Frequency Scaling)**：低負載時主動降頻 $f$ 並降低電壓 $V_{DD}$（因電壓為平方項，降壓效益顯著）。

* **靜態功耗降解方案**
  * **Power Gating**：利用 Power Switch 元件，在區塊休眠時直接切斷 VDD 供電，完全杜絕 $I_{leak}$。
  * **Multi-VT Cell Selection**：關鍵路徑（Critical Path）使用低閾值電壓（Low-VT）提升速度；非關鍵路徑使用高閾值電壓（High-VT）壓抑漏電流。

[回目錄](#toc)

---
<a id="m09d03"></a>

## 2026 年 9 月 3 日

## 今日進度：
### 刷題：複習 HDLbits - Shift Registers
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L7](https://www.youtube.com/watch?v=T0Ka9QG9t-o&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=9)


## 關鍵知識/詞彙：
### 電腦基本組成與馮·紐曼模型 (Basic Components & Von Neumann Model)

#### 電腦基本組成
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f8e732e2-dfbc-4f34-8e8b-d49a3efe5141" />


**執行任務的兩大要素**

- **電腦程式 (Computer Program)**：指定電腦必須執行的任務內容
- **電腦硬體 (The Computer)**：負責執行程式所指定的任務

**程式與指令概念**

| 名詞 | 定義 |
|---|---|
| 程式 (Program) | 一組指令的集合 (A set of instructions) |
| 指令 (Instruction) | 程式中最小的可執行單位 (Smallest piece of specified work)，明確指定電腦執行的動作 |
| 指令集 (Instruction Set) | 電腦設計上所能執行的所有可能指令之集合 |

#### 馮·紐曼模型 (The von Neumann Model)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/239495ab-65be-433d-afcc-3ea5d8ffd466" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/fea60f68-3206-477a-a52a-8942548626e6" />


- 由 John von Neumann 於 1946 年提出，為處理電腦程式的基礎執行模型
- 現今所有通用型電腦皆採用此架構

**五大核心組件**

1. **記憶體 (Memory)**：存放程式 (Program) 與資料 (Data)
2. **處理單元 (Processing Unit)**：包含算術邏輯單元 (ALU) 與暫存器，負責數據運算
3. **控制單元 (Control Unit)**：控制指令執行的順序與流程
4. **輸入設備 (Input)**：接收外部輸入（如鍵盤、滑鼠、磁碟）
5. **輸出設備 (Output)**：輸出處理結果（如螢幕、印表機、磁碟）

#### 記憶體架構與定址 (Memory Architecture)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b9259bc7-fa38-4cb7-b01a-17d52515a91d" />


**基本單位**：記憶體儲存位元 (Bits)，邏輯上組合為位元組 (Bytes, 8 bits) 或字組 (Words，如 8/16/32 bits)

**位址空間 (Address Space)** — 記憶體中唯一可識別位置的總數量：

| 架構 | 位址空間 | 位址長度 |
|---|---|---|
| LC-3 | $2^{16}$ 個位址 | 16-bit |
| MIPS | $2^{32}$ 個位址 | 32-bit |
| x86-64 | 最高 $2^{48}$ 個位址 | 48-bit |

**可定址性 (Addressability)**

- **Byte-addressable**：每個位址儲存 8 個位元 (1 Byte)
- **Word-addressable**：每個位址儲存一個字組 (Word)

#### 大端序與小端序 (Big Endian vs. Little Endian)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/51ceaf29-83d0-403e-a96e-2f2d3b0bc3d3" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8b092357-9537-4dd2-a5d9-1e2e9c0ee184" />


| 排列方式 | 定義 |
|---|---|
| 大端序 (Big Endian) | 最高有效位元組 (MSB) 存放在較低的記憶體位址；LSB 存放在較高位址 |
| 小端序 (Little Endian) | 最低有效位元組 (LSB) 存放在較低的記憶體位址；MSB 存放在較高位址 |

> 單一系統內部無影響，僅為設計慣例；但當 Big-endian 系統與 Little-endian 系統需要共享或交換資料時，必須進行轉換。

#### 記憶體存取機制：MAR 與 MDR
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3f27204b-6b0d-4b32-80aa-0474df22b11f" />


**核心暫存器**

- **MAR (Memory Address Register)**：存放要存取的記憶體位址
- **MDR (Memory Data Register)**：存放要寫入或剛讀出的資料內容

**操作步驟**

| 操作 | 步驟 |
|---|---|
| 讀取 (Read) | 1. 將目標位址載入 MAR<br>2. 記憶體該位址的資料被放置於 MDR 中 |
| 寫入 (Write) | 1. 將目標位址載入 MAR，將欲寫入的資料載入 MDR<br>2. 觸發寫入致能訊號 (Write Enable)，將 MDR 中的值寫入 MAR 指定的位址 |

#### 處理單元與暫存器檔案 (Processing Unit & Register File)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0292a560-b499-4979-84f2-744e9e4dca92" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a9bce139-6c4d-4818-813f-b96e665bed8d" />


- 記憶體容量大但存取速度慢；暫存器緊鄰 ALU，用於存放中間運算結果（例如計算 $((A+B) \times C) / D$ 時暫存 $A+B$ 的值），避免頻繁存取記憶體

**暫存器檔案 (Register File)**

| 架構 | GPR 數量 | 編號位元數 | 暫存器大小 |
|---|---|---|---|
| LC-3 | 8 個 (R0–R7) | 3-bit | 16 位元 |
| MIPS | 32 個 (R0–R31) | 5-bit | 32 位元 |

#### 控制單元 (Control Unit)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c338fc4a-6bd5-4504-be91-71c51950ffd7" />


- 如同樂團指揮家 (Conductor)，按順序逐步導引程式中每條指令的執行過程

**關鍵暫存器**

- **IR (Instruction Register)**：存放當前正在被處理/執行的指令
- **PC (Program Counter / IP)**：存放下一條即將被執行的指令記憶體位址

---

### 指令集架構與執行機制 (ISA & Instruction Execution)

#### 程式員可見狀態 (Programmer Visible State)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6673bb06-9613-494e-96f4-7dd68da4bc60" />


- 指程式員或編譯器在撰寫與執行程式時，能夠直接存取、感知與修改的硬體狀態
- 指令與程式的本質，即為定義如何轉換「程式員可見狀態」中的數值

**核心組成要素**

- **記憶體 (Memory)**：以位址作為索引的儲存陣列（從 $M[0]$ 到 $M[N-1]$）
- **暫存器 (Registers)**：在 ISA 中賦予特定名稱（而非記憶體位址），分為通用暫存器與特殊用途暫存器
- **程式計數器 (PC)**：存放當前或下一條即將執行指令的記憶體位址

#### 儲存程式與順序執行 (Stored Program & Sequential Execution)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/051b8140-5af7-4078-a427-baf7f53f7c29" />


- **儲存程式原理**：指令與資料皆儲存在記憶體中；通常指令長度會等於系統的字組長度
- **擷取-解碼-執行循環 (Fetch-Decode-Execute Cycle)**
  1. **Fetch**：處理器從記憶體擷取一條指令
  2. **Decode & Execute**：對該指令進行解碼並執行對應動作
  3. **Sequential Execution**：處理器自動接續執行下一條指令

**PC 遞增規則**

| 定址方式 | 範例架構 | PC 遞增規則 |
|---|---|---|
| 字組定址 (Word-addressable) | LC-3 | 每次遞增 1 |
| 位元組定址 (Byte-addressable) | MIPS | 每次遞增指令的位元組長度（指令長 4 Bytes，故 PC + 4） |

> MIPS 架構中，作業系統通常將 PC 初始化為 `0x00400000` 作為程式執行的起始位址。

#### 指令結構與類型 (Instruction Structure & Types)

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/362e9f1d-94be-43cf-8779-94b2d64fc9dc" />


- **指令 (Instruction)**：電腦處理的最基本單位；是電腦語言中的「字詞」，ISA 即為該語言的「詞彙表」
- **機器語言 (Machine Language)**：電腦可直接讀取的二進位表示法 (0/1)
- **組合語言 (Assembly Language)**：便於人類閱讀與撰寫的符號表示法

**指令組成成分**

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/30e3ac11-7593-484a-9a30-ffdfde7ba82c" />


- **操作碼 (Opcode)**：指定該指令要執行的動作 (WHAT)
- **操作數 (Operands)**：指定動作執行的對象或目標位置 (WHO)

**三大指令類型**

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e95fb88b-ace5-4875-9e94-a9e23a2d5c85" />


1. **運算指令 (Operate instructions)**：在 ALU 中執行算術或邏輯運算
2. **資料移動指令 (Data movement instructions)**：負責從記憶體讀取資料或將資料寫入記憶體
3. **控制流指令 (Control flow instructions)**：改變程式原有的順序執行流程

#### 指令格式與編碼 (Instruction Encoding)

**LC-3 — Operate Format (16 bits)**

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0d94a75d-3c26-4fc7-97c4-304eb75de438" />


| 欄位 | 位元範圍 | 說明 |
|---|---|---|
| OP | [15:12] (4 bits) | 操作碼（如 ADD=0001, AND=0101） |
| DR | [11:9] (3 bits) | 目的暫存器 |
| SR1 | [8:6] (3 bits) | 第一來源暫存器 |
| — | [5:3] (3 bits) | 控制位元（設為 000） |
| SR2 | [2:0] (3 bits) | 第二來源暫存器 |

```
0001 110 001 000 110  →  ADD R6, R2, R6   (R6 ← R2 + R6)
```

**MIPS — R-Type Format (32 bits)**

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/283e6ab4-fedc-4be2-9765-ca9e51c9b9b3" />


| 欄位 | 位元範圍 | 說明 |
|---|---|---|
| opcode | [31:26] (6 bits) | 固定為 0 |
| rs | [25:21] (5 bits) | 第一來源暫存器 |
| rt | [20:16] (5 bits) | 第二來源暫存器 |
| rd | [15:11] (5 bits) | 目的暫存器 |
| shamt | [10:6] (5 bits) | 位移量 |
| funct | [5:0] (6 bits) | 具體運算功能碼 |

> 適用於 3 個暫存器操作數的運算指令

#### 記憶體載入與定址模式 (Load Word & Addressing Mode)

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/68134495-05bb-436b-a30c-1a8aef341c96" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/eb7eb902-3e39-4a02-a512-70c02edda756" />


**載入指令概念**：高階語言 `a = A[i];` 對應組合語言 `load a, A, i`

- `load`：載入字組的助記碼
- `A`：基底位址 (Base address)
- `i`：偏移量 (Offset)，可為立即數/常數
- `a`：目的操作數 (Destination operand)
- 執行語意：`a ← Memory[A + i]`

**基底+偏移量定址 (Base+Offset Addressing Mode)**：指令透過「基底暫存器裡的值」加上「指定的偏移量」計算出最終記憶體目標位址。

| 架構 | 組合語言範例 | 語意 |
|---|---|---|
| LC-3 | `LDR R3, R0, #2` | `R3 ← Memory[R0 + 2]` |
| MIPS | `lw $s3, 2($s0)` | `$s3 ← Memory[$s0 + 2]` |

---

### 指令週期與控制指令 (Instruction Cycle & Control Flow)

#### 指令週期概述 (The Instruction Cycle)

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4b6eef8d-1b8d-49b9-8943-bb39832602d0" />


指令週期是指令被執行時所經歷的一系列階段，完整包含六個階段：

```
FETCH → DECODE → EVALUATE ADDRESS → FETCH OPERANDS → EXECUTE → STORE RESULT
```

**並非所有指令皆需要完整六階段**

| 指令 | 省略的階段 |
|---|---|
| LDR | 不需要 EXECUTE 階段 |
| ADD | 不需要 EVALUATE ADDRESS 階段 |
| `ADD [eax], edx` (x86) | 需要完整六個階段的範例 |

#### 擷取與解碼 (FETCH & DECODE)

**FETCH（擷取指令）**：從記憶體取得指令並載入至 IR，此階段為所有指令類型共通。

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/66ff34d1-053e-4bc9-8130-b3ec8ab7f1f7" />


1. 將 PC 的內容載入 MAR，並同步將 PC 遞增
2. 查詢記憶體，將記憶體讀出的指令放置於 MDR
3. 將 MDR 的內容載入至 IR

**DECODE（解碼指令）**：辨識指令類型並產生控制訊號，以供後續階段處理。

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/dd91a12a-fea6-4086-aa4c-31177608be93" />


- 以 4-to-16 解碼器為例，輸入為 IR[15:12] 的 4 個位元，用以辨識 16 種 Opcode 之一
- 剩餘的 12 個位元用於辨識處理該指令所需的其他資訊

#### 位址計算與操作數擷取

**EVALUATE ADDRESS（計算位址）**：計算處理指令所需的記憶體目標位址。

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/29d97b4f-1c70-4008-a859-d25e324e32f8" />


- LDR 需要：將暫存器內容加上偏移量，計算出欲從記憶體讀取的資料字組位址
- ADD 不需要：不涉及記憶體位址存取

**FETCH OPERANDS（擷取操作數）**：取得處理指令所需的來源操作數。

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9b85597c-4124-4878-8fe7-f2dbcf3a1c80" />


- LDR：將計算出的位址載入 MAR → 讀取記憶體 → 將來源操作數放置於 MDR
- ADD：直接從暫存器檔案取得來源操作數；部分微處理器可在 DECODE 同時同步進行暫存器操作數擷取

#### 執行與結果儲存

**EXECUTE（執行）**：執行指令的核心運算動作。

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d217c90b-2f58-4ec3-b9ff-a2b9a6c8f07e" />


- ADD：於 ALU 中執行加法運算
- XOR：於 ALU 中執行逐位元 XOR 運算

**STORE RESULT（儲存結果）**：將運算或處理結果寫回指定的目的地（暫存器或記憶體）。

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f6e048be-6483-492f-be30-2a139cdf9be4" />


> 當 STORE RESULT 完成後，隨即開啟一個全新的指令週期（重新進入 FETCH 階段）。

#### 改變執行順序 (Changing the Sequence of Execution)

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/149aecec-1ddb-4489-a88f-7ab563a4af25" />


- **順序執行 (Sequential Execution)**：預設情況下，程式按照指令順序依次執行
- **控制指令 (Control Instructions)**：允許程式進行非順序 (Out of sequence) 執行
  - 運作機制：控制指令在 **EXECUTE 階段** 透過將目標位址載入 PC 來改變程式計數器的值
  - 這會直接覆蓋/清除在 FETCH 階段時自動遞增的 PC 值，從而實現程式跳轉


[回目錄](#toc)

---
<a id="m09d14"></a>

## 2026 年 9 月 14 日

## 今日進度：

### 資料：複習7/3 - 9/14 內容


[回目錄](#toc)

---
<a id="m09d15"></a>

## 2026 年 9 月 15 日

## 今日進度：
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L8](https://www.youtube.com/watch?v=o2YvlUCv9d4&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=10)


## 關鍵知識/詞彙：
### LC-3 Architecture: Jump (JMP) 指令筆記
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f2aa81a4-3c03-42d7-b8d7-1792cba3b3db" />

> **核心概念**：`JMP` 是用來**改變程式指令的執行順序（控制流）**，而非修改資料。執行時會直接覆寫 **PC (Program Counter)**，讓 CPU 跳轉至指定記憶體位址繼續執行。

---

#### 1. JMP 指令特性

* **無條件跳轉 (Unconditional Branch / Jump)**：不需檢查任何條件標誌（如 N, Z, P），執行到即強制跳轉。
* **暫存器定址模式 (Register Addressing Mode)**：跳轉的目標位址儲存在指定的通用暫存器中（如 `R2`），運作邏輯為 `PC ← BaseR`。

---

#### 2. 指令格式 (16-bit Instruction Format)

| Opcode (4 bits) | Unused (3 bits) | BaseR (3 bits) | Unused (6 bits) |
| :---: | :---: | :---: | :---: |
| `1100` | `000` | `000` ~ `111` | `000000` |

* **Opcode (`1100`)**：LC-3 的 `JMP` 操作碼。
* **BaseR**：指定存放目標記憶體位址的暫存器編號（如 `010` 代表 `R2`）。

---

#### 3. 相關延伸指令 (Variations)

* **`RET` (Return)**：從副程式（Subroutine / Function）返回主程式。
  * 本質為 `JMP` 的特例：固定指定 `BaseR = R7`（即 `PC ← R7`）。
* **`JSR` / `JSRR` (Jump to Subroutine)**：呼叫副程式。
  * 在跳轉至新位址前，會先將目前的下一行位址自動存入 `R7`（記錄返回點），以利後續搭配 `RET` 返回。
---
### LC-3 Architecture: Control of the Instruction Cycle (FSM)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e96b1a13-34b3-45b9-839f-8562fdf2e2ea" />

> **核心概念**：LC-3 控制器本質上是一個 **有限狀態機 (Finite State Machine, FSM)**。它透過控制訊號（Control Signals）在不同狀態之間切換，驅動 CPU 完成完整的指令週期（Fetch → Decode → Execute）。

---

#### 1. 指令擷取階段 (FETCH Phase)

| 狀態 (State) | 微操作 (Micro-operation) | FSM 控制訊號與動作 (Control Signals) |
| :--- | :--- | :--- |
| **State 1** | `MAR ← PC`<br>`PC ← PC + 1` | • 觸發 `GatePC` 與 `LD.MAR`（把 PC 值送到 MAR）<br>• `PCMUX` 選擇 `+1` 並觸發 `LD.PC`（PC 自動遞增 1） |
| **State 2** | `MDR ← M[MAR]` | • 從記憶體讀取指令寫入 MDR |
| **State 3** | `IR ← MDR` | • 觸發 `GateMDR` 與 `LD.IR`（將指令載入至 IR 準備解碼） |

---

#### 2. 指令解碼與執行階段 (DECODE & EXECUTE)

### 解碼階段 (DECODE)
* **State 4**：解析 IR 中的 **Opcode**，根據不同的指令跳轉至對應的執行狀態序列。

### 執行階段 (EXECUTE) 範例
* **JMP 指令分支 (State 63)**：
  * 執行 `PC ← Register`（將指定暫存器的位址載入 PC）。
* **其他指令分支**：
  * **ADD**：前往 ADD 專屬的執行狀態群。
  * **LDR**：前往 LDR 專屬的執行狀態群。

---

#### 3. 週期的循環機制

所有指令在執行完最後一個狀態（Last state）後，控制邏輯都會**強制回到 State 1**，開始下一個指令的擷取流程。
---

### ISA (Instruction Set Architecture) 指令集架構
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3c831096-a8e2-4e5e-9eac-3b54180d4c0d" />

#### 1. 核心組成要素
* **指令集（Instruction Set）**：CPU 支援的基本指令，包含算術運算（`ADD`）、邏輯運算（`AND`）、資料搬移（`LOAD`/`STORE`）及流程控制（`JMP`）。
* **暫存器結構（Registers）**：定義 CPU 內部暫存器的數量、名稱與位元寬度（如 32-bit 或 64-bit）。
* **記憶體定址模式（Addressing Modes）**：規定 CPU 如何存取與尋找記憶體中的資料位置。
* **資料型態（Data Types）**：指定 CPU 原生支援的資料格式（如整數、單/雙精度浮點數、向量資料）。
---

#### 2. 常見的 ISA 分類

| 架構類型 | 特點 | 代表性 ISA | 主要應用領域 |
| :--- | :--- | :--- | :--- |
| **CISC** *(複雜指令集)* | 指令功能豐富、長度不固定，單一指令可完成較多動作。 | **x86 / x86-64** | 個人電腦 (Intel/AMD)、傳統伺服器 |
| **RISC** *(精簡指令集)* | 指令精簡且長度固定，執行效率高、功耗較低。 | **ARM**<br>**RISC-V** | 智慧型手機、Apple Silicon、嵌入式系統、開源硬體 |

---

#### 3. ISA vs. 微架構 (Microarchitecture)

* **ISA（介面契約）**：規定 CPU **「能做什麼」**（What to do）。
  * *範例*：定義指令 `ADD` 可以把兩個數字相加。
* **微架構（硬體實現）**：決定 CPU **「怎麼做」**（How to do）。
  * *範例*：Intel 與 AMD 都支援 x86 ISA（可執行相同的軟體），但兩家公司內部的電路設計與流水線（Pipeline）架構完全不同。
---
### ISA Concepts: Opcodes (操作碼) 
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b1a43221-8f64-4d5f-a273-2ca5124e55a0" />

> **核心概念**：Opcode（操作碼）是指令中用來指定 CPU 執行特定操作（如加法、跳轉、記憶體存取）的位元碼。指令集架構設計者可在「龐大複雜的 Opcode 集合」與「精簡基本的 Opcode 集合」之間進行設計選擇與權衡。

---

#### 1. Opcode 集合設計實例 (Opcode Set Sizes)

不同架構對 Opcode 數量的設計哲學各有不同：

* **HP Precision Architecture**：提供複合運算指令，例如單一指令完成 `A * B + C`（乘加運算 FMA）。
* **x86 ISA**：持續擴充 Opcode 數量以支援進階運算，如多媒體與矩陣平行運算擴充集（MMX, SSE, AVX, AMX）。
* **VAX ISA**：提供極度複雜的指令，例如單一 Opcode 即可在程式切換（Context Switch）前保存該程式的所有狀態資訊。

---

#### 2. 設計權衡 (Tradeoffs)

選擇 Opcode 的數量與複雜度時需考慮以下權衡：

| 權衡面向 | 說明 |
| :--- | :--- |
| **硬體複雜度 vs. 軟體複雜度** | 複雜 Opcode（CISC 哲學）可減少軟體指令數，但大幅增加硬體解碼與電路複雜度；簡化 Opcode（RISC 哲學）則硬體設計簡單，但需由軟體/編譯器組合更多指令。 |
| **指令執行延遲 (Latency)** | 複雜指令單次執行耗時較長；簡單指令單獨執行速度快，但完成複雜功能需要多條指令配合。 |

---

#### 3. LC-3 與 MIPS 的指令三大分類 (Three Types of Opcodes)

在 **LC-3** 與 **MIPS** 等精簡架構中，所有 Opcode 皆可歸類為以下三種基本型態：

1. **Operate（運算指令）**：進行算術或邏輯資料處理（如 `ADD`, `AND`, `NOT`）。
2. **Data Movement（資料搬移指令）**：在暫存器與記憶體或 I/O 之間傳輸資料（如 `LD`, `ST`, `LDR`）。
3. **Control（控制指令）**：改變程式的執行流程與 PC 指標（如 `BR`, `JMP`, `JSR`）。
---

### MIPS Architecture: Instruction Types (指令格式) 
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e83a78f0-b7f9-4cd3-b7e6-6dd677925924" />

> **核心概念**：MIPS 屬於 RISC 架構，所有指令長度皆固定為 **32-bit**。為了簡化硬體解碼器的設計，MIPS 將所有指令歸類為三種主要格式：**R-type**（暫存器）、**I-type**（立即數）與 **J-type**（跳轉）。

---

#### 1. R-type (Register Format)
用於暫存器之間的算術與邏輯運算（如 `add`, `sub`, `and`）及位移操作。

| 欄位名稱 | opcode | rs | rt | rd | shamt | funct |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **位元數** | 6 bits | 5 bits | 5 bits | 5 bits | 5 bits | 6 bits |

* **`opcode` (6 bits)**：固定為 `0`。
* **`rs` (5 bits)**：Source Register（第一個來源暫存器）。
* **`rt` (5 bits)**：Source Register（第二個來源暫存器）。
* **`rd` (5 bits)**：Destination Register（運算結果寫回的目的暫存器）。
* **`shamt` (5 bits)**：Shift Amount（位移量，非位移指令時為 0）。
* **`funct` (6 bits)**：Function Code（功能碼，當 `opcode = 0` 時，由此欄位指定具體的運算類型）。

---

#### 2. I-type (Immediate Format)
用於帶有常數（立即數）的運算、記憶體存取（`lw`, `sw`）及條件跳轉（`beq`, `bne`）。

| 欄位名稱 | opcode | rs | rt | immediate |
| :---: | :---: | :---: | :---: | :---: |
| **位元數** | 6 bits | 5 bits | 5 bits | 16 bits |

* **`opcode` (6 bits)**：指定操作碼（如 `addi`, `lw`, `sw` 等）。
* **`rs` (5 bits)**：Source Register（基底位址暫存器或第一個來源暫存器）。
* **`rt` (5 bits)**：Target Register（接收載入資料或運算結果的暫存器）。
* **`immediate` (16 bits)**：16 位元的常數數值或記憶體位址偏移量（Offset）。

---

#### 3. J-type (Jump Format)
用於無條件大範圍跳轉指令（如 `j`, `jal`）。

| 欄位名稱 | opcode | immediate |
| :---: | :---: | :---: |
| **位元數** | 6 bits | 26 bits |

* **`opcode` (6 bits)**：指定跳轉操作碼（如 `j`）。
* **`immediate` (26 bits)**：26 位元的目標記憶體跳轉位址（Target Address）。
---
### MIPS Architecture: R-Type Funct Field 
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4e445ad4-0ce2-46d7-8165-98bf81e9e612" />

> **核心觀念**：
> * **`Opcode` 固定為 0 (`000000`)**：在 MIPS 的 R-Type 指令中，`opcode` 欄位並不代表具體運算功能。
> * **`Funct` 決定操作**：真正決定 CPU 執行何種運算（位移、跳轉、系統呼叫、乘除法等）的是 **`funct` 欄位**。

---
### Data Types & Architectural Tradeoffs 

> [!NOTE]
> **核心概念**：指令集架構（ISA）定義了 CPU 原生支援的資料型態（Data Types）。支援更多資料型態是**程式設計師 (Programmer)** 與 **微架構師 (Microarchitect)** 之間的權衡（Tradeoff）。

---

#### 常見 ISA 的資料型態支援對比
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6b9149e5-fca0-4092-80c4-ff047e15ba4b" />

| ISA 架構 | 支援的資料型態 (Data Types) | 說明 / 數學公式 |
| :--- | :--- | :--- |
| **LC-3** | • **2's complement integers** *(二補數整數)* | 僅支援有號整數。<br>取負數（Negative）運算式：`X_neg = NOT(X) + 1` |
| **MIPS** | • **2's complement integers** *(二補數整數)*<br>• **Unsigned integers** *(無號整數)*<br>• **Floating point** *(浮點數)* | 支援多元型態，能直接進行無號數運算與浮點數算術。 |

---

#### 為何 ISA 需要不同的資料型態？ (Tradeoffs)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/381b8ffc-273b-41a6-9f85-b755de89646c" />

#### 1. 優點：對軟體/程式員有利 (Programmer Advantage)
* **更佳的高階語言映射**：硬體能直接處理高階程式語言中的資料結構，縮短軟體與硬體間的抽象差距。
* **減少指令數量與程式碼體積 (Code Size)**：
  * *矩陣運算*：單一專用指令即可完成，無需拆解為多條獨立的 `multiply` / `add` / `load` / `store` 指令。
  * *圖形運算*：原生支援複雜資料結構，避免大量基礎存取指令組合。

#### 2. 缺點：對硬體/微架構師不利 (Microarchitect Disadvantage)
* **大幅增加微架構設計工作量**：硬體工程師必須在晶片電路中實現支援這些資料型態的 ALU、暫存器與複雜控制邏輯。

---

#### 架構設計核心權衡總結

在設計 ISA 的資料型態時，主要考量以下兩項權衡：

1. **硬體複雜度 vs. 軟體複雜度 (Hardware vs. Software Complexity)**  
   * 支援更多型態 $\rightarrow$ 硬體變複雜，軟體/編譯器變簡單。  
   * 支援較少型態 $\rightarrow$ 硬體極簡，軟體需用多條基礎指令組合成複雜運算。
2. **運算延遲 (Latency of Operations)**  
   * **原生支援型態**：直接經由專用硬體電路執行，延遲低、速度快。  
   * **非原生支援型態**：需透過軟體演算法用多條指令模擬（如 LC-3 用軟體模擬浮點數），執行延遲極高。
---

### Data Types and Instruction Complexity (Semantic Gap) 筆記
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d544e7be-67f3-424b-bbbd-231f4569c262" />

> [!NOTE]
> **核心概念**：**語意隙縫（Semantic Gap）** 是指「CPU 指令與資料型態」和「高階程式語言（如 C++, Java, Python）」之間的抽象距離。資料型態的複雜度直接決定了指令集的語意層級（Semantic Level）。

---

#### 1. 語意隙縫 (Semantic Gap) 的分類對比

| 類型 | 小語意隙縫 (Small Semantic Gap) | 大語意隙縫 (Large Semantic Gap) |
| :--- | :--- | :--- |
| **指令與資料型態** | 複雜指令 + 複雜資料型態 | 簡單指令 + 簡單資料型態 |
| **硬體與高階語言關係** | 硬體指令極度貼合高階語言的操作邏輯，單一指令可完成高階數據結構動作。 | 硬體僅提供極簡基本功能，高階語言的複雜動作需由軟體/編譯器拆解成多條指令。 |
| **常見動作範例** | • 插入資料至雙向鏈結串列 (Doubly linked list)<br>• 矩陣相乘 (Multiply two matrices) | • 原始基礎運算：`load`, `store`, `add`, `multiply`, `nor` |
| **代表性 ISA / 架構** | **VAX ISA**<br>*(原生支援雙向鏈結串列、多維陣列指令)* | **Early RISC Machines**<br>*(早期 RISC 晶片僅原生支援整數型態與基礎操作)* |

---

#### 2. 觀念總結

* **CISC 哲學（小型 Semantic Gap）**：試圖縮小硬體與高階語言之間的距離，讓硬體做更多複雜的事，減輕編譯器負擔。
* **RISC 哲學（大型 Semantic Gap）**：保持硬體極簡與高執行效率，將複雜的語意轉換留給軟體與編譯器處理。
---
### Complex vs. Simple Instructions 筆記

> [!NOTE]
> **核心概念**：指令集架構設計的核心哲學在於「指令的粒度大小」。**複雜指令 (Complex Instruction)** 試圖單次完成大量工作；**精簡指令 (Simple Instruction)** 則提供最基礎的原生操作，由軟體組合出複雜功能。

---

#### 1. 複雜指令 vs. 精簡指令定義
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/494f418a-0c6c-437b-a313-4919378c2772" />

| 類型 | 特點說明 | 具體範例 |
| :--- | :--- | :--- |
| **Complex Instruction**<br>*(複雜指令)* | 單一指令可完成**大量工作與多個操作**（Does a lot of work）。 | • 插入資料至雙向鏈結串列 (`Insert in a doubly linked list`)<br>• 計算快速傅立葉變換 (`Compute FFT`)<br>• 字串複製 (`String copy`)<br>• 矩陣相乘 (`Matrix multiply`) |
| **Simple Instruction**<br>*(精簡指令)* | 單一指令僅完成**極少工作**（Does little work），作為構建複雜運算的基本原語（Primitive）。 | • 加法 (`Add`)<br>• 互斥或邏輯運算 (`XOR`)<br>• 乘法 (`Multiply`) |

---

#### 2. 複雜指令 + 資料型態的優缺點分析
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b380f473-1bb0-44d9-8087-e37b3c02f403" />

####  優點 (Advantages)
* **更緊密的編碼 (Denser encoding)** $\rightarrow$ **程式碼體積更小 (Smaller code size)**：
  * **提高記憶體利用率** (Better memory utilization)。
  * **節省晶片外頻寬** (Saves off-chip bandwidth)。
  * **提升快取命中率** (Better cache hit rate)。
* **簡化編譯器設計 (Simpler compiler)**：編譯器只需將高階語法對應至對應的複雜指令，不需花費大量精力進行微小指令層級的優化。

####  缺點 (Disadvantages)
* **限制編譯器的優化彈性 (Less optimization opportunity)**：
  * 由於指令封裝了較大區塊的工作（Larger chunks of work），編譯器無法進行精細粒度（Fine-grained）的指令重排與平行優化。
* **大幅增加硬體複雜度 (More complex hardware)**：
  * 將高階語意解碼並轉換為底層控制訊號（Control signals）的重擔全轉移至硬體，且硬體必須獨自承擔動態執行的優化責任。

#### Aside
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e10950c3-22a0-477a-9493-db2db70a65b5" />
---
# ISA Concepts: Addressing Modes (尋址模式) 筆記

> [!NOTE]
> **核心概念**：**尋址模式（Addressing Mode）** 是 CPU 指令用來**指定運算元（Operand）存放位置**的機制。不同的尋址模式決定了資料是如何被尋找與讀取的（從指令內部、暫存器，或是記憶體中）。

---

### LC-3 與 MIPS 的尋址模式比較

#### LC-3 支援的 5 種尋址模式
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/596c839c-5285-484a-8227-70ab29db183d" />

1. **Immediate / Literal (立即數/常數)**：運算元直接包含在指令本身的位元段中。
2. **Register (暫存器)**：運算元儲存於通用暫存器（`R0` ~ `R7`）中。
3. **Memory Addressing (記憶體尋址，包含 3 種)**：
   * **PC-relative (PC 相對尋址)**：以 PC 當前位址加上 Offset 算出記憶體位址。
   * **Indirect (間接尋址)**：指令指向的記憶體位址中，存放著「真正的目標位址」。
   * **Base+offset (基底加偏移量)**：指定基底暫存器加上 Offset 算出記憶體位址。

#### MIPS 的尋址模式特性
* 額外支援 **Pseudo-direct addressing (偽直接尋址)**：專門用於無條件跳轉指令（`j` 與 `jal`）。
* **不支援** Indirect addressing (間接尋址)：為了保持硬體設計簡單，避免多次存取記憶體。

---

#### 為何需要不同的尋址模式？ (Tradeoffs)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/298c79dd-fd0b-4706-8b0e-0c2131d1d262" />

提供多元尋址模式是 **程式設計師 (Programmer)** 與 **微架構師 (Microarchitect)** 之間的權衡：

#### 1. 優點：對軟體/程式員有利
* **更佳的高階語言映射**：某些資料結構的操作透過特定的尋址模式表達更為自然直覺。
* **減少指令數量與程式碼體積 (Reduced Code Size)**：
  * **一維/多維陣列索引 (Array indexing)**
  * **指標式存取 (Pointer-based / Indirection)**
  * **矩陣與稀疏矩陣元素索引 (Matrix & Sparse matrix indexing)**

#### 2. 缺點：對硬體與編譯器不利
* **增加微架構師工作量**：硬體電路必須加入更多算術單元（如 Adder）與多工器（MUX）來計算複雜位址。
* **增加編譯器決策複雜度**：編譯器有太多尋址選擇，需要花費更多運算來決定最優化的指令組合。

---

##### 尋址模式與語意隙縫 (Semantic Gap)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/547a453b-a740-4768-8a72-5c4561ce5a31" />

| 語意隙縫類型 | 尋址模式特性 | 特點 |
| :--- | :--- | :--- |
| **Small Semantic Gap** *(小語意隙縫)* | 複雜指令 + 複雜型態 + **多元尋址模式** | 貼近高階語言語法（如直接支援指標間接存取），但硬體控制邏輯變得非常複雜。 |
| **Large Semantic Gap** *(大語意隙縫)* | 精簡指令 + 簡單型態 + **精簡尋址模式** | 距離高階語言較遠，高階指標操作需拆成多條基礎指令，但極度貼近底層硬體控制訊號。 |
---

### LC-3 & MIPS: Operate Instructions (運算指令)
<img width="961" height="717" alt="image" src="https://github.com/user-attachments/assets/e37551bb-00e2-475e-a7e6-c9a80b843c55" />

> [!NOTE]
> **核心概念**：**運算指令（Operate Instructions）** 用於對資料進行算術或邏輯運算。不同架構在運算指令的豐富度上差異顯著：**LC-3** 僅提供 3 種最基本的運算指令，而 **MIPS** 則提供豐富的 R-type、I-type 以及浮點數（F-type）運算指令。

---

#### LC-3 的運算指令 (僅 3 種)

LC-3 的運算指令極為精簡，僅包含單元運算與二元運算：

| 指令 | 操作類型 (Operation Type) | 來源運算元數量 | 說明與邏輯 |
| :---: | :---: | :---: | :--- |
| **`NOT`** | **Unary** *(單元運算)* | 1 個 | 執行位元反轉 (Bitwise NOT)。 |
| **`ADD`** | **Binary** *(二元運算)* | 2 個 | 執行二補數加法 (2's complement addition)。 |
| **`AND`** | **Binary** *(二元運算)* | 2 個 | 執行位元及運算 (Bitwise AND，即 `SR1 & SR2`)。 |

---

#### MIPS 的運算指令 (多樣化支援)

相較於 LC-3，MIPS 提供更全面且豐富的運算指令種類：

* **R-type 運算指令** *(二元運算)*：
  * 支援多種暫存器之間的算術與邏輯運算，例如 `add`, `and`, `nor`, `xor` 等。
* **I-type 運算指令** *(立即數版本)*：
  * 為 R-type 指令對應的立即數變體，其中一個來源運算元為指令內嵌的常數（Immediate Operand），例如 `addi`, `andi`, `xori` 等。
* **F-type 運算指令** *(浮點數運算)*：
  * 專門用於處理浮點數算術（Floating-point operations）。

---

#### LC-3 vs. MIPS 運算指令對比

| 對比面向 | LC-3 | MIPS |
| :--- | :--- | :--- |
| **運算指令數量** | 極少（僅 3 種：`ADD`, `AND`, `NOT`） | 豐富（涵蓋多種算術、邏輯、位移與比較） |
| **立即數支援 (Immediate)** | `ADD` 與 `AND` 可帶 5-bit 立即數 | 提供完整專屬的 I-type 立即數指令 (16-bit) |
| **浮點數支援 (Floating Point)** |  無（需透過軟體演算法模擬） |  原生支援（專屬 F-type 浮點數指令集） |
---

### LC-3 Architecture: Immediate Mode Operations (ADD & AND) 

> [!NOTE]
> **核心概念**：LC-3 的運算指令（`ADD` 與 `AND`）支援**立即數模式 (Immediate Mode / Literal)**。透過將指令的 **Bit[5] 設為 `1`**，運算元可以直接取用指令內含的 5 位元常數（`imm5`），不需再存取第二個暫存器。`imm5` 必須先經過**符號擴充 (Sign-Extension, SEXT)** 轉為 16-bit 後方能送入 ALU 計算。

---

#### 指令格式 (16-bit Instruction Format)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/585b4b8a-712c-47dd-a625-60918d9d8d03" />

| 欄位名稱 | OP (Opcode) | DR (Destination) | SR1 (Source 1) | Mode Flag | imm5 (Literal) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **位元範圍** | Bit [15:12] | Bit [11:9] | Bit [8:6] | Bit [5] | Bit [4:0] |
| **寬度** | 4 bits | 3 bits | 3 bits | 1 bit | 5 bits |
| **說明** | 操作碼 (`0000`~`1111`) | 目的暫存器 (`R0`~`R7`) | 第一來源暫存器 | **固定為 `1`** | 5-bit 二補數常數 |

---

#### 支援指令與運算邏輯

* **`ADD` (Opcode = `0001`)**：
  * **微操作邏輯**：$\text{DR} \leftarrow \text{SR1} + \text{sign-extend}(\text{imm5})$
* **`AND` (Opcode = `0101`)**：
  * **微操作邏輯**：$\text{DR} \leftarrow \text{SR1} \text{ AND } \text{sign-extend}(\text{imm5})$

---

#### 實例解析：`ADD R1, R4, #-2`
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1ab7af3a-efd5-4ce3-bab1-512d9f33540d" />

#### 機器碼轉換 (Machine Code Breakdown)

| 欄位 | OP | DR | SR1 | Flag | imm5 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **語意** | `ADD` | `R1` | `R4` | 立即數模式 | `-2` |
| **十進位/符號** | 1 | 1 | 4 | 1 | -2 |
| **二進位機器碼** | `0001` | `001` | `100` | `1` | `11110` |

* **完整 16-bit 機器碼**：`0001 001 100 1 11110`

---

#### 硬體資料路徑 (Datapath Execution Flow)

1. **符號擴充 (SEXT)**：`imm5` 數值 `11110` (-2) 經由 SEXT 電路擴充成 16-bit 的 `1111111111111110`。
2. **多工器選擇 (MUX Selection)**：Bit[5] 為 `1`，訊號控制 MUX 切換至 `1` 號通道，選擇將擴充後的立即數送入 ALU 的 B 端輸入。
3. **ALU 計算**：
   * **Input A**：從 Register File 讀取 `R4` 的值。
   * **Input B**：16-bit 符號擴充後的 `-2`。
   * **Operation**：ALU 執行加法運算。
4. **結果寫回 (Writeback)**：ALU 運算結果寫回 Register File 中的指定目的暫存器 `R1` (DR)。
---

### Instructions with One Literal in MIPS（I-type 指令）

#### 格式
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f34342fc-4ae4-49e4-aa22-4f61bac70d91" />

I-type 指令包含 2 個暫存器運算元 + 1 個立即值（immediate）。

| 欄位   | opcode | rs    | rt    | imm    |
|--------|--------|-------|-------|--------|
| 位元數 | 6 bits | 5 bits| 5 bits| 16 bits|

- **opcode**：運算類型（operation）
- **rs**：來源暫存器（source register）
- **rt**：
  - 在部分指令中是**目的暫存器**（如 `addi`, `lw`）
  - 在部分指令中是**來源暫存器**（如 `sw`）
- **imm**：立即值 / literal

---

#### 範例：ADD Immediate（addi）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e9e4763f-c0ba-423b-931c-b76fea712c50" />

**組合語言：**
```asm
addi $s0, $s1, 5
```

**運算語意：** rt ← rs + sign-extend(imm)

#### 解析對照
- `addi` 的 opcode = `8` → 二進位 `001000`
- `$s1` = 暫存器 17 → `10001`
- `$s0` = 暫存器 16 → `10010`
- 立即值 `5` → 16-bit sign-extend → `0000 0000 0000 0101`
---
### MIPS vs. LC-3 減法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/98df4c95-05a7-4a97-ad63-859cbe0a22dc" />

#### 減法指令的有無

| 架構 | SUB 指令 | 減法立即值指令 |
|------|----------|----------------|
| MIPS |  有 `sub` |  無 `subi`（不需要） |
| LC-3 |  無 |  無 |

#### 各架構如何做減法

**MIPS**：直接用 `sub` 指令
```asm
sub $s3, $t0, $s2
```

**LC-3**：沒有減法指令，靠「取二補數再相加」
```asm
NOT R4, R3        ; 先取反
ADD R5, R4, #1    ; 再+1 → 得到二補數
ADD R6, R2, R5    ; 相加 = 相減
```

#### 立即值減法怎麼辦（a = b - 3）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8856abbc-cb0b-454a-b4e5-058648e42cc1" />


兩者都不需要額外的減法立即值指令，直接用**加法指令 + 負數**：

- MIPS：`addi $s1, $s0, -3`
- LC-3：`ADD R1, R0, #-3`

#### 核心觀念

- **MIPS**：有 sub，但省略 subi，因為 addi 的立即值本身可正可負
- **LC-3**：連 sub 都省略，用 NOT + ADD #1 組出二補數
- **共同設計哲學**：硬體只需要「加法器」，減法用二補數轉換即可完成 → 簡化控制邏輯，代價是指令數變多（尤其 LC-3）
---
### Data Movement Instructions
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f515f61f-ecfc-41a1-9a42-70de57219bea" />

#### LC-3 資料搬移指令
LC-3 共有七種資料搬移指令：
```
LD, LDR, LDI, LEA, ST, STR, STI
```

#### Load / Store 指令格式

| 欄位 | 位元範圍 |
|------|----------|
| Opcode | [15:12] |
| DR 或 SR | [11:9] |
| Address generation bits | [8:0] |

**四種定址模式（Addressing Modes）**：
1. PC-Relative Mode
2. Indirect Mode
3. Base+Offset Mode
4. Immediate Mode

#### MIPS 對照
MIPS 的 load/store 指令只有兩種定址模式：
- Base + offset
- Immediate

---
### Base+Offset 與 Immediate Mode 

#### Base+Offset Mode（LDR/STR）
- 語意：`DR ← Memory[BaseR + sign-extend(offset6)]`
- 跟 PC-Relative 的差別：基準點是**暫存器**而非 PC，所以能指向記憶體中任何位置
- **MIPS 的 `lw`/`sw` 就是同一種模式**，這是 LC-3 與 MIPS 唯一共通的定址方式

#### Immediate Mode（LEA）
- 語意：`DR ← PC + sign-extend(PCoffset9)`
- 跟 PC-Relative（LD）長得很像，但**關鍵差異：LEA 不存取記憶體**，只是把算出來的位址本身存進暫存器（所以叫 Load *Effective Address*）
- MIPS 沒有 LEA，而是用 `lui` + `ori` 組出 32-bit 常數

---

#### 四種定址模式總表（核心重點）

| 定址模式 | 指令 | 基準 | 讀記憶體次數 |
|----------|------|------|--------------|
| PC-Relative | LD/ST | PC | 1 |
| Indirect | LDI/STI | PC → 再讀一次 | 2 |
| Base+Offset | LDR/STR | 暫存器 | 1 |
| Immediate | LEA | PC | 0（只算位址） |

**重點結論**：MIPS 只留 Base+Offset 和 Immediate 兩種，捨棄 PC-Relative 和 Indirect —— 呼應 RISC「精簡指令、用多道指令組合出複雜功能」的設計哲學。
---

### Control Flow Instructions 重點
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c9de9077-d218-4d90-a4c3-b3a9f7e99ed3" />

- 功能：讓程式可以**不按順序執行**（out of sequence）
- 分兩大類：**條件分支（Conditional branches）**、**無條件跳躍（Unconditional jumps）**

#### 條件分支
- 用途：做決策（例如 if-else）
- LC-3 用**三個 condition codes** 來實現

#### 跳躍（Jumps）
- 用途：實作 **迴圈（Loops）** 與 **函式呼叫（Function calls）**
- 對應指令：LC-3 的 `JMP`、MIPS 的 `j`
---

### Conditional Control Flow（Conditional Branching）

#### 1. Condition Codes（LC-3 獨有機制）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0188304f-7c29-416c-a2c7-7be7945d2b5f" />

- 每次寫入任何 GPR（R0-R7）時，會自動更新 3 個單一位元的 condition code：**N（負）、Z（零）、P（正）**
- 三者互斥，同時只會有一個被 set：
  - 寫入值 < 0 → N=1
  - 寫入值 = 0 → Z=1
  - 寫入值 > 0 → P=1
- **x86、SPARC** 也是使用 condition code 機制的例子（MIPS 沒有這個機制）

#### 2. LC-3 的條件分支：BR 系列
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2a0e1264-95ba-440d-8502-3804ec1cce1f" />

- **n, z, p**（指令位元）：決定這次分支要「測試」哪些 condition code
- **N, Z, P**（實際狀態暫存器的值）：目前的條件狀態

**思考題（重點）：**
- `n=z=p=1`（即 `BRnzp`）→ 不管條件為何都成立 → **等同無條件跳躍**
- `n=z=p=0` → 沒有任何條件被測試 → **恆不跳躍（等同 no-op）**

#### 3. MIPS 的條件分支：beq（Branch if Equal）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5273da99-0f4d-4cc7-a710-c8f3f1a29b3c" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/fe5db9fd-d0ac-4284-b274-4e125af65b5e" />

- 直接比較兩個暫存器：`rs == rt`
- `PC ← PC + sign-extend(offset) * 4`（乘 4，因為位址以 byte 為單位，指令固定 4 bytes）
- 變化：`beq, bne, blez, bgtz`

#### 4. LC-3 vs. MIPS 設計理念比較

| 比較項目 | LC-3 | MIPS |
|----------|------|------|
| 判斷依據 | 隱含的 condition code（N/Z/P） | 直接比較兩個暫存器 |
| 條件產生時機 | ALU 每次寫暫存器時自動更新 | 分支指令本身內建比較邏輯 |
| 額外硬體需求 | 需要 3 個狀態暫存器並隨時同步更新 | 不需要額外狀態，但分支指令要做比較運算 |

**核心結論**：LC-3 用「隱式狀態（condition codes）」做分支判斷，MIPS 用「顯式比較（直接比較兩暫存器）」——這是 ISA 設計哲學的又一次體現，也是許多現代 ISA（如 RISC-V）選擇捨棄 condition code 機制的原因之一。
---


[回目錄](#toc)

---
<a id="m09d16"></a>

## 2026 年 9 月 16 日

## 今日進度：
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L9](https://www.youtube.com/watch?v=l8KpCtprJpc&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=11)


## 關鍵知識/詞彙：
### How to Change the Semantic Gap Tradeoffs
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e2ca1fd4-76f2-4023-adcc-1e6d3c9f2788" />

#### 核心概念與階層架構
* **核心策略**：Translate from one ISA into a different "implementation" ISA（將源 ISA 轉譯為不同的實作 ISA）。
* **HLL (High-Level Language)**：高階程式語言層。
* **X86-64 (複雜 ISA)**：
  * 包含複雜指令（Complex Inst）、資料型別與定址模式。
  * 與 HLL 之間的語意落差較小 (**Small Semantic Gap**)。
* **Software or Hardware Translator (軟體或硬體轉譯器)**：位於兩層 ISA 之間，負責將複雜指令轉換為簡化指令。
* **ARM v8.4 (Implementation ISA / 實作 ISA)**：
  * 採用簡化的指令、資料型別與定址模式。
* **HW Control Signals (硬體控制訊號)**：最底層，直接驅動硬體運作的控制訊號。

#### Example
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/86231892-35d9-4937-9236-b7a7ad052f55" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/538a1bb2-c359-4ef9-af92-b159d433ab45" />

#### 1. 核心機制與 DCO 任務

* **設計理念**：放棄傳統複雜的硬體亂序執行（Out-of-Order）設計，採用大型順序執行（In-Order）核心，並將指令排列與優化的重任交給軟體層。
* **Dynamic Code Optimizer (DCO)**：軟體層的核心推手，主要執行兩大任務：
    * **指令轉譯**：將 ARM 指令集轉譯為 Denver 本地的原生格式（Native Format）。
    * **程式碼最佳化**：挖掘單一執行緒中的指令級平行度（ILP），並重新排列指令以避開硬體停頓（Stalls）。

#### 2. 動態最佳化流程與技術 (Optimize Once, Use Many Times)

* **運作機制**：硬體解碼器與執行單元收集動態輪廓資訊（Dynamic Profile Information），送交 Optimizer 生成最佳化微碼（Optimized µcode），並快取於 **Optimization Cache** 以供重複調用。
* **主要優化技術**：
      * **迴圈展開**（Unrolls Loops）與**暫存器重命名**（Renames registers）
      * **載入與儲存重排**（Reorders Loads and Stores）
      * **改善控制流程**（Improves control flow）
      * **移除無用計算**（Removes unused computation）
      * **提昇冗餘計算**（Hoists redundant computation）與**下移罕見執行計算**（Sinks uncommonly executed computation）
      * **改善指令排程**（Improves scheduling）
---
### Principle: Indirection
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2854a977-ba74-4f16-8d72-bd84e3958d21" />

#### 核心概念與權衡

* **經典名言**：「計算機科學中的任何問題，都可以透過增加另一個間接層來解決。」（"Any problem in computer science can be solved with another level of indirection."）
  * **提出者**：David Wheeler（引用自 Butler Lampson 的 *"Principles for Computer Systems Design"*）
* **主要優勢**：引進間接層後，系統設計的權衡關係將被改變，並能開啟新的功能與架構可能性。
* **主要代價**：間接性會帶來額外的**複雜度（Complexity）**與**延遲（Latency）**。
* **後續應用**：此原則將在後續討論**虛擬記憶體（Virtual Memory）**時再次出現。

---
### ISA-level Tradeoffs: Number of Registers
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/aae92f1d-6457-4b79-a2fc-2fe8db4dc07b" />

#### 影響層面 (Affects)

* **位址編碼**：編碼暫存器位址所需的位元數（Bits）。
* **高速儲存容量**：能同時保留在高速儲存區（Register File）中的數值數量。
* **微架構成本**：暫存器檔案（Register File）的實體大小、存取時間（Access Time）與功耗（Power Consumption）。

#### 暫存器數量多的優缺點 (Large number of registers)

* **優點 (+)**：
  * 允許編譯器進行更佳的**暫存器分配（Register Allocation）**與優化，進而減少記憶體存取（Fewer saves/restores）。
* **缺點 (-)**：
  * **指令長度變大**（Larger instruction size）。
  * **暫存器檔案尺寸變大**（Larger register file size）。

* **案例對比**：此權衡關係先前已在 **LC-3 vs MIPS** 的比較中展現。
  
---
### 馮紐曼架構 vs. 資料流模型（Dataflow Model）

#### 1. 核心執行機制對比
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a516b309-2cb3-4a53-9b4a-60ad9e08c2df" />

* **馮紐曼模型（Von Neumann Model）**
  * **控制流驅動（Control Flow）**：指令執行嚴格依循 **程式計數器（Program Counter, PC）** 的定序。除非遭遇轉移指令，否則預設為單線順序執行。
  * **狀態隱喻**：將程式視為一連串對記憶體位置進行讀寫與改寫的狀態轉移過程。

* **資料流模型（Dataflow Model）**
  * **資料流驅動（Data Flow）**：**完全取消 PC** 的概念。指令的觸發（Fire）純粹取決於「所需運算元（Operands）是否已全部到位」。
  * **相依性導向**：指令不關心執行順序，僅宣告計算結果要傳送給誰。只要資料相依性滿足，該節點即可立即運算，本質上具備極高的指令級平行度（ILP）。

---

#### 2. 計算流程範例解析
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0218847e-0e22-48a8-915b-d682afd7353c" />

以計算式 `z = (a + b - b * 2) * (a + b + b * 2)` 為例：

* **順序執行邏輯（馮紐曼）**：
  必須被強制拆解為 5 個有嚴格前後順序的步驟：`v = a + b` $\rightarrow$ `w = b * 2` $\rightarrow$ `x = v - w` $\rightarrow$ `y = v + w` $\rightarrow$ `z = x * y`。即便部分步驟彼此獨立，受限於單線 PC，硬體仍被迫按順序擷取與執行。
* **圖形執行邏輯（資料流）**：
  將計算表達為**有向無環圖（DAG）**：
  * **Stage 1（無相依）**：`a + b` 與 `b * 2` 可同時並行計算。
  * **Stage 2（相依於 Stage 1）**：`v - w` 與 `v + w` 可同時並行計算。
  * **Stage 3（相依於 Stage 2）**：執行最後的乘法產出 `z`。

---

#### 3. 架構權衡與現代處理器啟示

* **程式設計直覺**：馮紐曼模型貼近人類的步驟式思維（Mental Model），變數與指令順序易於除錯與追蹤；資料流模型雖然最符合數學邏輯，但對於大型軟體開發與狀態管理極為抽象。
* **硬體實作成本**：純 Dataflow 架構需要昂貴的資料比對與派發機制（Token Matching），維護資料傳送網路的複雜度過高。
* **現代微架構折衷**：現代高效能 CPU（如 Out-of-Order 亂序執行核心）本質上是**「上層介面呈現馮紐曼 ISA，底層微架構以 Dataflow 方式執行」**的混合體，藉此兼具軟體相容性與硬體平行度。

---
### 資料流架構（Dataflow Architecture）

#### 1. 節點觸發與 ISA 指令格式設計
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9be297f0-264a-4718-b11d-1a1ad69c58f1" />

* **Token 驅動（Token-Driven）**：資料流節點（Node）不依賴 PC 定序，僅在所有輸入端均收到 **Token**（代表運算元 Ready）時被觸發（Fire）並執行。
* **反向定址（Push-based Routing）**：
  * **傳統 ISA**：指令指定「從哪裡（暫存器/記憶體）讀取輸入」。
  * **Dataflow ISA**：格式包含 `[Opcode | Ready Bit | Argument | Dest. Of Result]`。計算結果不存回暫存器，而是直接 **Push（推送）** 到後續目標指令的輸入欄位中。

---

#### 2. 資料流程式邏輯分析
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7b4e6a1d-97ed-439a-b457-5addf0adc82e" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/aac42ea6-e257-4a45-a98f-091cb9a6ca27" />

* **控制流的資料化**：資料流架構沒有傳統的分支指令（Jump/Branch），而是利用 **Branch 節點（BR）** 結合布林值 Token 來導向資料（True 走迴圈，False 走輸出）。
* **圖形執行流程（以輸入 $N$ 與初始值 $1$ 為例）**：
  1. **條件判斷**：檢查目前 $N$ 是否 $> 0$，產生 Bool Token 送入 BR 節點。
  2. **迴圈疊代（$N > 0$）**：當判斷為 True，將累乘值與 $N$ 送入乘法器（`*`），同時對 $N$ 進行減一操作（`DEC`），結果重新迴送至輸入端。
  3. **終止輸出（$N \le 0$）**：當判斷為 False，BR 節點將最終累乘結果導向 `OUT`。
* **演算法解析**：此資料流圖實現的是 **階乘計算（Factorial）**，故 `OUT` 的數值為 **$N!$**（當 $N=0$ 時輸出 $1$）。

---

#### 3. 硬體實作挑戰與權衡

* **Token Matching 開銷**：硬體必須建立動態匹配儲存器（Matching Store）來比對並集齊不同指令所需的 Token。當程式規模放大時，Token 匹配與搜尋的開銷會急劇膨脹。
* **資料複製與路由成本**：為了將同一份資料傳給多個不同節點，必須顯式引入 **Copy 節點**，這會產生額外的指令與傳輸開銷。

---
### ISA 階層設計與微架構（Microarchitecture）解耦權衡

#### 1. ISA 階層的抉擇：是否引入程式計數器（PC）？
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/470c526d-f977-4077-9f01-8bcd3155c47d" />

* **有 PC（Control-Driven / 順序執行）**
  * **機制**：指令由 PC 定序，預設順序遞增執行。
  * **優勢**：開發直覺，編譯器設計相對簡單，除錯與狀態追蹤容易。
  * **劣勢**：強加了順序限制，隱蔽了潛在的指令級平行度（ILP）。

* **無 PC（Data-Driven / 資料流執行）**
  * **機制**：取消 PC，指令僅在運算元 Ready 時自動觸發。
  * **優勢**：極大化平行度擷取（Parallelism Extraction）。
  * **劣勢**：軟體維護困難、狀態不易追蹤，硬體 Token Matching 複雜度過高。

---

#### 2. 四大維度架構權衡（High-Level Tradeoffs）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0338921f-0859-46e2-96dc-82cc8e8e6249" />

選擇 Control-Driven 或 Data-Driven 必須評估以下關鍵指標：

| 評估維度 | Control-Driven (有 PC) | Data-Driven (無 PC) |
| :--- | :--- | :--- |
| **程式設計難易度** | 低（符合傳統步驟式思維） | 高（複雜的狀態與資料流追蹤） |
| **編譯器開發難易度** | 低（對應傳統語法架構） | 高（需拆解為複雜數據流圖） |
| **平行度擷取能力** | 低（受限於單線 PC） | 極高（本質並行） |
| **硬體控制複雜度** | 低（簡單 Fetch/Decode） | 高（需要動態 Token 匹配機制） |

---

#### 3. 核心觀念：ISA 契約與微架構實作的解耦

* **ISA 層（Programmer-Visible Contract）**：
  * 定義了**「軟體視角看到的執行順序」**。若 ISA 承諾的是順序模型，程式員只需假設指令是依序執行的。
* **微架構層（Underlying Implementation）**：
  * 決定**「硬體實際上的執行機制」**。
* **微架構黃金法則（Sequential Illusion）**：
  微架構可以用**任何順序**（如以 Dataflow 方式進行 Out-of-Order 亂序執行）來處理指令；只要在將結果提交並更新至軟體可見的狀態時（State Commitment），**嚴格維持 ISA 承諾的語意順序**即可。

---
### 現代馮紐曼抽象與「電腦架構」定義演進技術

#### 1. 現代處理器中的馮紐曼模型：介面與實作的解耦
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ad46829f-451c-49b2-b118-5ae4428d2bbd" />

* **介面層（ISA）的統一**：幾乎所有現代主流 ISA（如 x86、ARM、MIPS、RISC-V、POWER 等）在對外呈現的軟體介面上均採用馮紐曼模型。
* **實作層（Microarchitecture）的演進**：微架構底層運作早已偏離傳統馮紐曼模型的單線順序執行，關鍵演進包含：
  * **流水線化（Pipelining）**：如 Intel 80486，將指令執行階段重疊。
  * **多指令並行（Superscalar）**：如 Intel Pentium，單週期可發射多條指令。
  * **亂序執行（Out-of-Order Execution）**：如 Intel Pentium Pro，打破程式順序以極大化平行度。
  * **獨立 Cache 架構**：採用分離的指令與資料快取（具備哈佛架構特徵）以消除記憶體存取瓶頸。
* **核心價值（Abstraction Barrier）**：底層所有非馮紐曼模型的運作細節皆對軟體**完全隱蔽**，成功讓軟體享有簡單的順序程式設計模型，同時硬體獲得極致的執行效能。

---

#### 2. 「電腦架構（Computer Architecture）」定義的範疇演進
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/26d76dea-4395-4621-8760-a1c225354b2f" />

* **傳統定義（狹義 / ISA-Only，Gene Amdahl, 1964）**
  * **定義範疇**：僅涵蓋「程式員所能看到的系統屬性（Conceptual Structure & Functional Behavior）」。
  * **核心概念**：將介面規範與底層的資料流組織、控制邏輯及實體硬體實作明確劃分開來。

* **現代定義（廣義 / ISA + Implementation）**
  * **定義範疇**：結合軟硬體介面設計（ISA）與硬體組件的選擇、互連與優化實作。
  * **核心目標**：電腦架構是一門平衡的科學與藝術，旨在系統性地滿足**功能（Functional）**、**效能（Performance）**、**功耗（Energy Consumption）**與**成本（Cost）**等多維度工程目標。

---
### 微架構（Microarchitecture）與 ISA 關係深層解析

#### 1. 微架構的本質與「一線多實作」
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/97093bed-9ea6-4ed0-acce-3159ec918e8f" />

* **微架構（$\mu$arch）定義**：ISA 是軟硬體的協定與抽象介面，而微架構則是該介面在硬體電路上的**具體實作方式（Implementation）**。
* **一對多關係（One-to-Many Mapping）**：同一個 ISA 可以擁有無數種完全不同的微架構實作：
  * **x86 家族**：從早期的 Intel 80486、Pentium，到現代的 Golden Cove、Sapphire Rapids 以及 AMD Ryzen，全都執行同一套 x86 ISA，但內部的微架構設計已翻新數十代。
  * **ARM 家族**：包含注重省電的 Cortex-M 系列、高效能 Cortex-A 系列，以及 Apple 的 A 系列與 M 系列晶片、NVIDIA Denver 等。

---

#### 2. 「油門與引擎」類比：介面契約與實作自由度
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d0b0f563-2c7e-497f-9fc5-3bbd16c88cfd" />

* **直覺類比**：
  * **ISA（油門踏板）**：提供給駕駛（程式員/編譯器）的控制介面，定義「踩下踏板等於加速」的規範。
  * **微架構（引擎內部構造）**：實現「加速」的具體機械結構（如直列四缸、V8 雙渦輪、純電馬達）。駕駛不需要知道引擎如何運作，只需會踩油門。
* **實作自由度（Implementation Freedom）**：
  只要微架構嚴格遵守 ISA 所規範的結果與行為，硬體設計者擁有完全的自由度去替換底層電路。
  * **指令級範例**：ISA 僅定義 `ADD` 加法指令，但微架構可以選擇採用 **波紋進位加法器（Ripple Carry Adder）**、**先行進位加法器（Carry Lookahead Adder）** 或 **位元串列加法器（Bit Serial Adder）** 來實現。

---

#### 3. 核心思考：為什麼微架構的演進速度遠快於 ISA？

投影片提出了一個關鍵問題：**「市場上有極少的 ISA（x86, ARM, RISC-V），卻有數不清的微架構，為什麼？」**

* **1. 軟體生態與後向相容性（Software Compatibility）**
  * 修改 ISA 的成本極其昂貴，因為這意味著整個軟體生態系（編譯器、作業系統、所有應用程式）都需要重新編譯或重寫。為了維護數十年累積的軟體資產，ISA 必須保持高度穩定。
* **2. 半導體技術與物理極限的驅動（Hardware Technology Scaling）**
  * 摩爾定律與製程演進（如 7nm $\rightarrow$ 3nm）讓電晶體預算大幅增加，硬體設計者必須持續推出新的微架構（如引入流水線、多指令發射、亂序執行、分支預測器）來將物理資源轉化為實際效能。
* **3. 市場分眾與權衡需求（Trade-off Diversity）**
  * 同一個 ISA 需要覆蓋從「毫瓦級嵌入式裝置」到「百萬瓦級超級電腦」的需求。設計者透過調整微架構（如順序執行 vs. 亂序執行、快取大小、管線深度），可在功耗、成本與效能之間做出最佳權衡，而無須改變軟體層面的 ISA。

---
### 微架構範疇與 ISA 屬性判別技術

#### 1. 微架構的核心邊界與技術範疇
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/53a2052e-9738-4d8b-9ccd-4fe945d65027" />

* **微架構邊界原則**：凡是**「在硬體層級實作、且對上層軟體完全透明（Transparent to Software）」**的設計，均屬於微架構範疇。
* **微架構涵蓋的關鍵技術**：
  * **執行與平行度優化**：流水線（Pipelining）、順序/亂序執行（In-order vs. Out-of-order）、超純量（Superscalar）多指令發射、投機執行（Speculative Execution）。
  * **記憶體子系統**：快取架構設計（層級、容量、組相聯度、替換策略）、資料預擷取（Prefetching）、記憶體存取調度策略。
  * **能耗與可靠度管理**：時脈門控（Clock Gating）、動態電壓/頻率調整（DVFS）、硬體除錯與錯誤修正（ECC/Error Correction）。

---

#### 2. ISA vs. 微架構（$\mu$arch）屬性判別對照表
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/657666ce-652e-4f0c-b185-c9beedbd2d39" />

理解兩者區分的關鍵在於：**「軟體/程式員是否能直接感知或存取該屬性？」**

| 屬性項目 | 歸屬層級 | 判別說明與理由 |
| :--- | :--- | :--- |
| **ADD 指令的 Opcode** | **ISA** | 軟體/編譯器必須精確知道機器碼格式才能產生可執行的二進位檔案。 |
| **ALU 加法器類型**<br>*(Bit-serial / Ripple-carry / CLA)* | **微架構** | 硬體邏輯閘的實現方式，完全不影響軟體執行的邏輯結果。 |
| **通用暫存器數量** | **ISA** | 暫存器名稱與數量（如 $R_0 \sim R_{31}$）會直接暴露在組合語言中供程式員使用。 |
| **MUL 指令執行的 Clock Cycles 數** | **微架構** | 指令執行所需的時間週期屬於硬體效能實作細節，不影響 ISA 語意。 |
| **暫存器檔案的 Ports 數量** | **微架構** | 暫存器檔案（Register File）開了幾個 Read/Write Ports 是硬體並行讀取的設計。 |
| **是否採用流水線執行（Pipelining）** | **微架構** | 流水線重疊執行指令的過程對程式員隱蔽，軟體看到的仍是指令逐條生效。 |
| **程式計數器（Program Counter, PC）** | **ISA** | PC 代表系統當前的控制狀態，可被分支指令修改或被除錯器（Debugger）讀取。 |

---

#### 3. 設計約束與目標（Design Constraints & Goals）

* **微架構的核心任務**：微架構並非獨立存在，而是工程師在特定的 **PPA（Performance, Power, Area / 效能、功耗、面積）** 與成本/可靠度約束下，實現 ISA 規範的最佳化解法。
* **解耦的效益**：正因為微架構能將流水線、快取與亂序執行等複雜技術隱藏在 ISA 介面之下，處理器廠商才能在不破壞舊有軟體生態的情況下，持續透過微架構創新提升晶片效能。

---
### 設計點（Design Point）與權衡決策
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/15e714c0-d2c7-480f-aca2-b8235a8a254f" />

* **核心定義**：由「問題空間（Application Space）」與「目標市場/使用者」所決定的一組設計考量與優先順序，直接主導 ISA 與微架構層面的權衡（Trade-offs）。
* **多維度評估指標**：
  * **效能與能耗**：算力效能（Performance）、峰值功耗/散熱限制（Thermal）、能量效率與續航（Energy/Battery Life）。
  * **成本與時程**：晶片開發與製造成本（Cost）、產品上市時間（Time to Market）。
  * **品質與安全**：系統可用性（Availability）、可靠度與正確性（Reliability & Correctness）、安全性與可預測性（Security & Predictability）。

---

### 電腦架構的「藝術」本質（Why Is It Art?）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/494d8d4d-19fd-4f99-8c85-627f2af45386" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a2227e51-e513-40c6-8620-c231e7a04d5c" />

* **樞紐定位**：架構師位於軟硬體抽象層級（Stack）的核心交會點（ISA & Microarchitecture），負責銜接上層應用與底層硬體。
* **非確定性決策**：未來的軟體應用、市場趨勢與物理製程皆處於持續變動且無法完全預知的狀態，無法單靠公式導出唯一解答，需要前瞻性的權衡判斷。

---

### 架構師的雙向前瞻觀照機制（Look Up & Down, Forward）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e248cc8b-8470-477b-a281-6c90536c076c" />

* **Look Up and Forward（向上前瞻）**：
  * **目標**：持續觀察並預測上層軟體與使用者側的動態演變。
  * **範疇**：新興演算法、程式語言、執行時期系統（Runtime System）、應用問題空間以及使用者行為特質的改變。
* **Look Down and Forward（向下前瞻）**：
  * **目標**：持續掌握並預測底層硬體物理極限與新技術發展。
  * **範疇**：邏輯設計（Logic）、電路結構（Circuits）、物理電子特性（Electrons）的新能力與限制。

---
### 機器指令處理與狀態轉換機制技術

#### 1. ISA 視角的指令處理：抽象有限狀態機（Abstract FSM）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/040dce08-2332-4e86-901f-bbc2bc18f88b" />

* **狀態轉換公式**：指令執行的本質即為結構狀態的轉移 $AS \rightarrow AS'$。
  * **$AS$ (Architectural State)**：指令執行前「軟體/程式員可見」的系統狀態（如暫存器、PC、記憶體內容）。
  * **$AS'$ (Architectural State')**：指令執行完成後「軟體/程式員可見」的新狀態。
* **原子性與單次躍遷（Atomic & Single Transition）**：
  * 在 ISA 的抽象定義中，指令執行具備**原子性**，不存在任何「中間狀態（Intermediate States）」。
  * 軟體視角下，每執行一條指令僅發生一次狀態轉移。

---

#### 2. 微架構視角的實作：微架構狀態（Microarchitectural State, MS）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7b7ee914-5ab8-4c08-974f-1709f820b91d" />

* **解耦與效能優化**：微架構負責實現 $AS$ 如何轉變為 $AS'$，為了極大化執行速度，硬體可自由引入軟體不可見的**微架構狀態（MS）**。
* **狀態轉移策略選擇**：
  * **單週期模型（Single-Cycle）**：硬體於單一 Clock Cycle 內直接完成 $AS \rightarrow AS'$ 轉換。
  * **多週期/流水線模型（Multi-Cycle / Pipelined）**：指令執行跨越多個 Clock Cycles，歷經一系列內部狀態轉移（$AS \rightarrow AS+MS_1 \rightarrow AS+MS_2 \dots \rightarrow AS'$），最後才正式 Commit 至 $AS'$。
* **關鍵約束**：無論硬體內部經過多複雜的中間狀態（$MS$），最終提交的結果必須嚴格契合 ISA 規範所定義的 $AS'$ 語意。

---
### 單週期指令處理引擎（Single-Cycle Engine）核心機制
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/cba15f03-ec3d-495f-83c8-2c486f0c52e3" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/57e0f979-30b3-408b-b825-910f8c8e0c44" />

* **單週期執行約束 (Single-Cycle Execution)**：每條指令從擷取、解碼到執行的完整過程，必須嚴格限制在單一 Clock Cycle 內完成。
* **純組合邏輯路徑 (Pure Combinational Logic)**：控制與算術路徑完全由組合邏輯組成，執行過程中不存在任何中間暫存或軟體不可見的微架構狀態（No Intermediate States）。
* **狀態同步轉換 (Synchronous State Transition)**：
  * **週期開始 (Clock Start)**：硬體讀取當前的結構狀態 $AS$。
  * **週期結束 (Clock End)**：組合邏輯訊號穩定後，於時脈邊緣（Clock Edge）將計算結果一次性鎖存至新的結構狀態 $AS'$。

---
### 單週期與多週期架構對比（Single-cycle vs. Multi-cycle Machines）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c14cdeb0-574b-4c8e-b205-8a49e7407f7b" />

* **單週期機器 (Single-Cycle Machines)**：
  * **執行機制**：每條指令於單一 Clock Cycle 內執行完畢，所有狀態更新於指令執行結束時完成。
  * **關鍵缺點**：時脈週期時間（Cycle Time）受限於**最慢的指令**，導致 Clock Cycle Time 過長且整體效率低落。

* **多週期機器 (Multi-Cycle Machines)**：
  * **執行機制**：將指令處理切割為多個 Clock Cycles / 階段（Stages）分步執行。
  * **狀態更新**：執行期間可進行微架構內部狀態的更新，但**結構狀態（Architectural State）**仍於指令最後結束時統一更新。
  * **核心優勢**：時脈週期時間僅需由**最慢的單一階段（The slowest "stage"）**決定，顯著提升時脈頻率。

* **模型合規性**：無論是單週期還是多週期架構，在微架構層級（Microarchitecture Level）皆嚴格遵循馮紐曼模型（von Neumann Model）的順序執行語意。

---


[回目錄](#toc)

---
<a id="m09d19"></a>

## 2026 年 9 月 19 日

## 今日進度：
### 刷題：複習 HDLbits - Shift Registers
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L10](https://www.youtube.com/watch?v=DbnRJRfKhM4&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=13)


## 關鍵知識/詞彙：
### 指令處理引擎的核心組成（Datapath vs. Control Logic）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8d514319-da87-41dd-b174-4b7e2685a22b" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b7ae0550-a291-4ed7-871d-5b5b516b227b" />

指令執行的本質，是由功能單元將資料從原始狀態轉換至新狀態。一個完整的指令處理引擎可拆解為 **Datapath** 與 **Control Logic** 兩大硬體模組：

* **資料路徑（Datapath）**：負責實際儲算、傳送與轉換資料訊號的硬體組件。
  * **功能單元（Functional Units）**：對資料執行具體算術與邏輯運算（如 ALU）。
  * **流向傳輸結構（Hardware Structures）**：引導資料流向運算單元與暫存器的硬體通路，包含導線（Wires）、多工器（Muxes）、解碼器（Decoders）與三態緩衝器（Tri-state buffers）。
  * **儲存單元（Storage Units）**：存放資料狀態的硬體元件（如 Registers）。

* **控制邏輯（Control Logic）**：負責決策與發號施令的硬體組件。
  * **控制訊號產生**：根據指令內容解碼並產生控制訊號（Control Signals），指示 Datapath 各元件應該對資料執行何種動作。
---
### 效能分析與量化模型 (Performance Analysis)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/63144dc1-f21a-4808-ac74-887ccacdaa69" />

#### 1. 執行時間計算公式
* **單一指令執行時間**： $\text{CPI} \times \text{Clock Cycle Time}$ 
* **程式總執行時間**： $\text{Instruction Count} \times \text{Average CPI} \times \text{Clock Cycle Time}$
---

#### 2. 單週期 vs. 多週期效能權衡

| 架構類型 | CPI 特性 | Clock Cycle Time | 核心瓶頸 / 優勢 |
| :--- | :--- | :--- | :--- |
| **單週期 (Single-cycle)** | 固定 $\text{CPI} = 1$ | 長（受限於最慢指令） | 簡單指令被迫陪慢指令發呆 |
| **多週期 (Multi-cycle)** | 可變 CPI（追求低 $\text{Average CPI}$ ） | 短（僅受限於最慢單一步驟） | **具備 2 個獨立優化槓桿** |

---

#### 3. 多週期架構的兩大優化槓桿 (Two Degrees of Freedom)
* **縮短 Cycle Time**：週期時間只需滿足最慢的「單一階段」，大幅提升系統主頻。
* **優化 Average CPI**：簡單指令少走幾週期、複雜指令多走幾週期，拉低整體平均 CPI。
---

### 單週期微架構設計基礎 (Single-Cycle Microarchitecture)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/18c0488d-0648-4658-a6b0-c91e6fc2928b" />

#### 1. 核心狀態元件與存取語意 (State Elements & Timing Semantics)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/43375a76-7f9a-4525-b014-320285d80c5e" />

* **狀態元件構成**：
  * **PC (Program Counter)**： $32 \text{-bit}$ 暫存器，儲存當前指令位址。
  * **Instruction Memory**：僅需讀取埠（輸入位址，組合邏輯輸出指令）。
  * **Register File**：包含 32 個 $32 \text{-bit}$ 暫存器，具備 2 個讀取埠 (Read Ports) 與 1 個寫入埠 (Write Port)。
  * **Data Memory**：具備讀寫能力，由寫入使能訊號（Write Enable, WE）控制。

* **關鍵 Timing 語意假設**：
  * **組合邏輯讀取 (Combinational Read)**：讀取為非同步/純組合邏輯行為，只要位址輸入穩定，資料經傳播延遲（Propagation Delay）後即可直接輸出。
  * **同步寫入 (Synchronous Write)**：寫入必須由**時脈正邊緣 (Rising Clock Edge)** 觸發（當使能訊號激活時），確保同一週期內不會因中間寫入污染讀取結果。

---

#### 2. 單週期記憶體模型之理想假設
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/bcd30440-dbfe-4628-8d0f-05c9170f5f84" />


* **無握手協定 (No Handshaking / Ready Signal)**：假設記憶體與暫存器極快且能在單一 Cycle 內穩定完成，無需透過 `Ready` 等握手訊號讓 CPU 暫停（Stall）或等待。
* **時脈邊緣定界**：硬體臨界路徑（Critical Path）必須能完整涵蓋「讀取指令 $\rightarrow$ 解碼 $\rightarrow$ 運算 $\rightarrow$ 讀寫記憶體 $\rightarrow$ 寫回」的全套組合邏輯延遲。

---

#### 3. 指令處理五大通用階段 (5 Generic Execution Steps)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/bdc84e17-1eac-47e1-a034-a972320f407a" />

單週期 Datapath 將每條指令的執行邏輯拆解為以下五個標準區塊：

1. **IF (Instruction Fetch)**：根據 PC 從指令記憶體取出指令，並計算下一個 PC 位址。
2. **ID/RF (Instruction Decode / Register Fetch)**：解碼指令並從 Register File 讀取來源運算子。
3. **EX/AG (Execute / Address Generation)**：ALU 執行算術/邏輯運算，或計算記憶體存取位址。
4. **MEM (Memory Access)**：對 Data Memory 進行讀取（Load）或寫入（Store）。
5. **WB (Writeback)**：將運算結果或記憶體讀出資料寫回至 Register File。
---

### 算術與邏輯指令之單週期資料路徑設計 (R-Type & I-Type Datapath)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a10b0215-ea9a-4b82-9d44-e10cd0b53e11" />

#### 1. R-Type 指令資料路徑 (純暫存器算術/邏輯)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/36b10586-8c6c-4210-ae04-4f93f0b131ae" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5b94980e-e1bb-4049-b7fc-7d919f9cee1f" />


* **執行語意**： $\text{GPR}[rd] \leftarrow \text{GPR}[rs] + \text{GPR}[rt]$ 且 $\text{PC} \leftarrow \text{PC} + 4$
* **基本路徑設計**：
  * **PC 更新**：透過獨立加法器於單一週期內完成 $\text{PC} + 4$ 計算。
  * **暫存器存取**：由指令 $\text{bits}[25:21]$ ($rs$) 與 $\text{bits}[20:16]$ ($rt$) 讀取兩組來源運算子；目的暫存器位址固定由 $\text{bits}[15:11]$ ($rd$) 指定。
  * **ALU 運算與寫回**：ALU 直接接收兩組暫存器輸出進行運算，運算結果直接拉回 Register File 的寫入埠，並透過控制訊號 $\text{RegWrite} = 1$ 觸發寫入。

---

#### 2. 整合 I-Type 指令之資料路徑擴充 (R-Type + I-Type)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/814070a9-535d-4bd0-a4ec-dcfe3eef9177" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/fb41c875-889c-44aa-b891-934728a8bfda" />


* **執行語意 (如 ADDI)**： $\text{GPR}[rt] \leftarrow \text{GPR}[rs] + \text{SignExtend}(\text{Immediate})$ 且 $\text{PC} \leftarrow \text{PC} + 4$
* **硬體衝突與 MUX 解決機制**：
  為讓同一套硬體同時支援 R-Type 與 I-Type 指令，必須透過多工器（MUX）進行硬體資源共享與訊號路由：

| 硬體衝突點 | 解決機制 | 控制訊號與選擇邏輯 |
| :--- | :--- | :--- |
| **目的暫存器位址衝突** | 導入 **RegDest MUX** | R-Type 切換至 $\text{bits}[15:11]$ ($rd$)；I-Type 切換至 $\text{bits}[20:16]$ ($rt$) |
| **ALU 第二輸入源衝突** | 導入 **ALUSrc MUX** | R-Type 選擇暫存器讀出資料 2；I-Type 選擇 $32\text{-bit}$ 擴充後的立即數 |
| **立即數寬度不匹配** | 導入 **Sign Extend Unit** | 將 $16\text{-bit}$ 立即數（$\text{bits}[15:0]$）進行 2 的補數符號擴充至 $32\text{-bit}$ |

---

#### 3. 硬體設計權衡 (Engineering Trade-offs)

* **硬體復用（Resource Reuse）**：透過在關鍵節點插入 MUX，用極小面積代價使 ALU 與 Register File 可同時處理暫存器與立即數型態的指令。
* **組合邏輯延遲（Combinational Delay）**：新增的 MUX 與 Sign Extend 單元增加了信號傳播路徑（Propagation Path），會微幅拉長組合邏輯穩定所需的時間，進而影響單週期的 Clock Cycle Time 下限。
---
#### Data Movement 指令格式與語意
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7423d0ab-a9a9-4e6a-91df-02698b1ffba9" />

#### 1. Load 指令 (`lw`)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a7b73ba5-be39-4d9a-9b54-aeab0d04fa24" />

* **語法與編碼**：`lw $rt, offset($rs)`（例如 `lw $s3, 8($s0)`），屬於 **I-Type** 指令，Opcode 為 **35**。
* **欄位結構**：`op` (31-26) | `rs` (base, 25-21) | `rt` (target, 20-16) | `offset` (15-0)。
* **硬體執行語意**：
  1. $\text{PC} \leftarrow \text{PC} + 4$
  2. $\text{address} = \text{sign-extend}(\text{offset}) + \text{GPR}[\text{base}]$
  3. $\text{GPR}[\text{rt}] \leftarrow \text{MEM}[\text{address}]$

#### 2. Store 指令 (`sw`)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d6886f75-49ce-4c63-ae39-54d348a5f90e" />

* **語法與編碼**：`sw $rt, offset($rs)`（例如 `sw $s3, 8($s0)`），屬於 **I-Type** 指令，Opcode 為 **43**。
* **欄位結構**：`op` (31-26) | `rs` (base, 25-21) | `rt` (source, 20-16) | `offset` (15-0)。
* **硬體執行語意**：
  1. $\text{PC} \leftarrow \text{PC} + 4$
  2. $\text{address} = \text{sign-extend}(\text{offset}) + \text{GPR}[\text{base}]$
  3. $\text{MEM}[\text{address}] \leftarrow \text{GPR}[\text{rt}]$

---

### Load-Store Datapath 硬體架構與控制訊號
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/13a58cd2-6203-4764-8caa-76c1cf152125" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5b9ccb2d-429f-45c7-af99-f7ce5d3346fd" />

#### 1. 關鍵硬體元件與資料傳輸

* **PC 加法器**：固定輸入 4，計算下一條指令位址 ($\text{PC} + 4$)。
* **Sign Extend**：將指令中 16-bit 的 offset 擴充為 32-bit 符號數，提供給 ALU 計算位址。

#### 2. 控制訊號與多工器 (MUX) 切換邏輯
* **`RegDest` (`isItype`) MUX**：
  * **0 (R-Type)**：選擇位元 15-11 (`rd`) 作為寫入暫存器目標。
  * **1 (I-Type/Load)**：選擇位元 20-16 (`rt`) 作為寫入暫存器目標。
* **`ALUSrc` (`isItype`) MUX**：
  * **0 (R-Type)**：選擇暫存器讀出的 `Read data 2` 進行算術運算。
  * **1 (I-Type)**：選擇擴充後的 **32-bit 立即數 (`Sign extend`)** 與 `Read data 1` 相加計算記憶體位址。
* **`MemtoReg` (`isLoad`) MUX**：
  * **0 (R-Type)**：將 **`ALU result`** 寫回暫存器。
  * **1 (Load)**：將 Data Memory 讀出的 **`Read data`** 寫回暫存器。
* **記憶體讀寫與暫存器寫入控制**：
  * **`MemRead` (`isLoad`)**：Load 指令時設為 1，允許從 Data Memory 讀取。
  * **`MemWrite` (`isStore`)**：Store 指令時設為 1，允許寫入 Data Memory。
  * **`RegWrite` (`!isStore`)**：Store 指令時設為 0，避免錯將資料寫入暫存器檔案中。
---
#### Read data 1 與 Read data 2 解析

在暫存器檔案（Registers）中，這兩者皆為從暫存器讀出的 **32-bit 資料數值**：

* **Read data 1**
  * **來源**：由 `Read register 1` 輸入的暫存器編號（對應指令中的 $rs$ / `base` 欄位）決定。
  * **去向**：直接傳入 **ALU 的第一個輸入端**。
  * **用途**：在 `lw` / `sw` 指令中作為記憶體計算的基底位址（Base Address）；在 R-Type 指令中作為第一個算術/邏輯運算元。

* **Read data 2**
  * **來源**：由 `Read register 2` 輸入的暫存器編號（對應指令中的 $rt$ 欄位）決定。
  * **去向與用途（雙路徑）**：
    1. **流向 `ALUSrc` MUX**：若是 R-Type 指令，經多工器選取後傳入 ALU 作為第二個運算元。
    2. **流向 `Data memory` 的 `Write data`**：若是 Store 指令（`sw`），此數值即為準備寫入記憶體的數據內容。

---
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4ea721f2-0f28-465a-ae83-35ad45ca38fc" />

### 1. 無條件跳轉指令 (Unconditional Jump: `j`)

#### 指令格式與語意 (J-Type)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/833a9d49-aed2-483b-b712-8b881379701c" />

* **語法與格式**：`j target`，屬於 J-Type 指令，Opcode 為 2 (6-bit)，包含 26-bit 的 `immediate` 目標位址欄位。
* **目標位址計算 (Target Address)**：
  `Target = { (PC + 4)[31:28], immediate[25:0], 2'b00 }`
  將遞增後的 `PC + 4` 最高 4 位元、26-bit 立即數與低位補上的 `2'b00`（左移 2 位元）進行串接（Concatenate），組成 32-bit 跳轉目標位址。
* **執行語意**：無條件將計算出的 `Target` 寫入 PC (`PC <- Target`)。

#### Datapath 與控制訊號
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6f7b1899-1613-4530-b9de-1fb0f02e7fde" />

* **位址串接**：透過 `concat` 單元結合 `PC + 4` 的高 4 位元與指令擴充後的 28 位元位址。
* **控制邏輯 (`isJ` / `PCSrc`)**：切換 PC 輸入端的多工器（MUX），使 PC 更新為跳轉目標位址。
* **不破壞原則 (Do No Harm)**：未參與跳轉的硬體元件需保持停用狀態（`RegWrite = 0`、`MemWrite = 0`、`MemRead = 0`），防止錯誤寫入暫存器或記憶體。

---

### 2. 條件分歧指令 (Conditional Branch: `beq`)

#### 指令格式與語意 (I-Type)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1898163b-5bb0-4e15-afbc-3b1a89958144" />

* **語法與格式**：`beq $rs, $rt, offset`，屬於 I-Type 指令，Opcode 為 4 (6-bit)，包含 `rs` (5-bit)、`rt` (5-bit) 及 16-bit `offset`。
* **目標位址計算 (Branch Target)**：
  `Branch Target = (PC + 4) + (sign_extend(offset) << 2)`
  將 16-bit 立即數進行符號擴充（Sign-Extend）後左移 2 位元（乘 4），再與 `PC + 4` 相加。
* **條件判斷與執行語意**：
  * 若 `GPR[rs] == GPR[rt]`，則 `PC <- Branch Target`
  * 否則，`PC <- PC + 4`
* **常見變體**：`beq` (相等)、`bne` (不相等)、`blez` (小於等於 0)、`bgtz` (大於 0)。

#### Datapath 與控制訊號
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c64aa9b1-9706-40d0-b07f-882575e725fd" />

* **相等比較**：讀取 `Read data 1` (`rs`) 與 `Read data 2` (`rt`)，經由 ALU 執行減法運算（`sub`），輸出 `bcond` (Zero) 訊號至分歧控制邏輯判斷兩暫存器是否相等。
* **目標位址加法器**：使用獨立加法器（`Add Sum`）將 `PC + 4` 與左移 2 位元後的符號擴充立即數相加。
* **控制訊號**：`RegWrite = 0`（不寫入暫存器），根據 ALU 比較結果與控制訊號組合決定 `PCSrc` 訊號，以切換下一條指令位址。
---
### 完整單週期資料路徑 (Single-Cycle Datapath) 整合
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/75589ec4-542d-4e3c-ae40-a0109aa78d53" />

* **整合目標**：將 R-Type（算術/邏輯）、I-Type（`lw` / `sw` / `beq`）與 J-Type（`j`）指令的核心硬體路徑完整整合於單一架構中[cite: 28]。
* **省略項目**：此完整電路圖中暫未包含 `JAL`、`JR` 與 `JALR` 等暫存器跳轉指令[cite: 28]。

---

#### 1. 控制單元 (Control Unit) 訊號輸出總覽

* **主控制單元 (Control)**：接收 `Instruction [31-26]` (Opcode) 作為輸入，解碼後產生所有控制多工器與讀寫的控制訊號[cite: 28]。
* **ALU 控制單元 (ALU control)**：接收 `ALUOp` 與 `Instruction [5-0]` (Funct)，輸出最終的 `ALU operation` 控制運算類型[cite: 28]。

#### 2. 核心控制訊號與 MUX 切換邏輯：
* **`RegDst`**：控制目標暫存器寫入編號 MUX[cite: 28]。
  * `0`：選擇 `Instruction [20-16]` (`rt`，用於 Load 指令)[cite: 28]。
  * `1`：選擇 `Instruction [15-11]` (`rd`，用於 R-Type 指令)[cite: 28]。
* **`ALUSrc`**：控制 ALU 第二個運算元輸入 MUX[cite: 28]。
  * `0`：選擇暫存器讀出值 `Read data 2`（用於 R-Type 與 `beq`）[cite: 28]。
  * `1`：選擇擴充後的 32-bit 立即數 `Sign extend`（用於 `lw` 與 `sw` 位址計算）[cite: 28]。
* **`MemtoReg`**：控制寫回暫存器檔案的資料來源 MUX[cite: 28]。
  * `0`：選擇 `ALU result`（用於 R-Type 指令）[cite: 28]。
  * `1`：選擇 Data Memory 讀出的 `Read data`（用於 `lw` 指令）[cite: 28]。
* **`RegWrite`**：暫存器寫入致能訊號（執行 R-Type 與 `lw` 時為 1，`sw` / `beq` / `j` 時為 0）[cite: 28]。
* **`MemRead` / `MemWrite`**：記憶體讀取與寫入致能訊號（分別在 `lw` 與 `sw` 指令時設為 1）[cite: 28]。

---

#### 3. 下一條指令位址 (PC) 選擇邏輯

更新 PC 位址需經過兩級多工器 (MUX) 進行判斷：

1. **第一級 MUX (`PCSrc2 = Branch AND bcond`)**[cite: 28]：
   * **條件判斷**：當控制訊號 `Branch = 1` 且 ALU 減法運算結果滿足條件 (`bcond / Zero = 1`) 時，AND 閘輸出 1[cite: 28]。
   * **切換結果**：AND 閘輸出 1 時選擇 **Branch Target** (`(PC + 4) + (Sign-extend << 2)`)；否則維持 **`PC + 4`**[cite: 28]。
2. **第二級 MUX (`PCSrc1 = Jump`)**[cite: 28]：
   * **切換結果**：當 `Jump = 1` 時，優先選擇 **Jump Address** (`{ (PC+4)[31:28], Instruction[25-0], 2'b00 }`) 作為下一個 PC 位址；當 `Jump = 0` 時，傳遞第一級 MUX 的選擇結果[cite: 28]。

---
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9248aaf5-8a11-47ea-9bd2-d6450905ccfe" />

### 1. 單週期硬體控制邏輯 (Single-Cycle Hardwired Control)

* **控制邏輯性質**：控制訊號為組合電路（Combinational Function），其輸入直接來自從記憶體讀取的指令 `Inst = MEM[PC]`[cite: 30]。
* **涵蓋指令範圍**：
  * 所有 **R-Type** 與 **I-Type** 的 ALU 計算指令[cite: 30]。
  * 記憶體存取指令：`lw` 與 `sw`[cite: 30]。
  * 條件分歧指令：`beq`, `bne`, `blez`, `bgtz`[cite: 30]。
  * **省略指令**：跳轉類指令 `j`, `jr`, `jal`, `jalr`[cite: 30]。

---

### 2. MIPS 三大指令格式與欄位劃分

硬體控制單元主要依據指令前 6 位元的 `opcode`（以及 R-Type 的 `funct` 欄位）進行解碼並輸出控制訊號[cite: 30]：

* **R-Type (Register Type)**[cite: 30]：
  * **欄位結構**：`opcode` (6 bits, 固定為 `0`) | `rs` (5 bits) | `rt` (5 bits) | `rd` (5 bits) | `shamt` (5 bits) | `funct` (6 bits)[cite: 30]
  * **用途**：暫存器對暫存器的算術與邏輯運算[cite: 30]。
* **I-Type (Immediate Type)**[cite: 30]：
  * **欄位結構**：`opcode` (6 bits) | `rs` (5 bits) | `rt` (5 bits) | `immediate` (16 bits)[cite: 30]
  * **用途**：立即數算術運算、`lw`/`sw` 記憶體位址計算與條件分歧[cite: 30]。
* **J-Type (Jump Type)**[cite: 30]：
  * **欄位結構**：`opcode` (6 bits) | `immediate` (26 bits)[cite: 30]
  * **用途**：大範圍無條件跳轉[cite: 30]。
---
### Single-Cycle Microarchitecture: Analysis

#### 1. 核心觀念

* **CPI = 1**：Single-cycle 架構下，每條指令都固定花費 1 個 cycle 執行完畢（`CPI = 1`）
* **時脈週期由最慢指令決定**：每條指令實際執行時間不同，但因為所有指令共用同一個 clock cycle，所以 clock cycle time 必須配合**最慢的那條指令**（即使大部分指令根本不需要那麼長時間）
* **Critical Path = 最慢指令的處理時間**：整個電路設計的關鍵路徑（critical path），就是由執行時間最長的那條指令的資料路徑（datapath）所決定

---

#### 2. 指令處理的六個階段 (Instruction Processing Cycle)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d32e8425-27cd-4fc3-92b8-1a2a31541fff" />

在 single-cycle 架構下，所有六個階段都在**一個machine clock cycle** 內完成：

| # | 階段 | 縮寫 |
|---|---|---|
| 1 | Fetch（指令擷取） | IF |
| 2 | Decode + 暫存器操作數擷取 | ID/RF |
| 3 | Execute / 計算記憶體位址 | EX/AG |
| 4 | 記憶體操作數擷取 | MEM |
| 5 | Store / Writeback 結果 | WB |

> 注意：並非每條指令都會用到全部階段（例如 R-type 不需要 MEM，Jump 不需要 EX/MEM/WB）。

---

#### 3. Example Single-Cycle Datapath 延遲分析
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d71806ee-0457-42e4-b7aa-b84d05174b8a" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a26eaaf9-84e5-4f91-af12-91dd977945d4" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/add81d81-4ab2-42a7-9853-0b0648c2f293" />

**假設各元件延遲：**

* 記憶體單元（讀或寫）：`200 ps`
* ALU 與加法器：`100 ps`
* 暫存器檔案（讀或寫）：`50 ps`
* 其他邏輯或線路延遲：`0 ps`

**各指令實際延遲組成：**

| 指令 | IF (mem) | ID (RF) | EX (ALU) | MEM (mem) | WB (RF) | 總延遲 |
|---|---|---|---|---|---|---|
| R-type | 200 | 50 | 100 | — | 50 | `400 ps` |
| I-type | 200 | 50 | 100 | — | 50 | `400 ps` |
| LW（Load Word） | 200 | 50 | 100 | 200 | 50 | `600 ps` |
| SW（Store Word） | 200 | 50 | 100 | 200 | — | `550 ps` |
| Branch | 200 | 50 | 100 | — | — | `350 ps` |
| Jump | 200 | — | — | — | — | `200 ps` |

**結論：**

* `LW` 是六種指令中延遲最長者（`600 ps`），因為它需要經過完整的 IF → ID → EX → MEM → WB 五個步驟，且用到最慢的記憶體單元兩次（IF 擷取指令 + MEM 讀資料）
* 因此在 single-cycle 設計中，**整體 clock cycle time 必須設為 600 ps**，才能讓最慢的 LW 指令正確完成
* 這也直接說明了 single-cycle 架構的缺點：即使是只需要 200 ps 的 Jump 指令，也必須「陪著」LW 等滿 600 ps 才能進入下一個 cycle，造成大量硬體資源閒置浪費 → 這正是後續 pipeline 設計要優化的方向
---

### 1. 為什麼 Single-Cycle 架構不夠好

#### 1.1 真實世界的記憶體遠比想像慢
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/bbda0d64-c22c-4776-a00d-4aaa227fcd17" />

* 現實中記憶體不是「魔法」，存取時間可能長達 `150ns`
* 若把「暫存器對暫存器的 ADD / jump」跟「一次記憶體存取」綁在同一個 clock cycle 裡，會非常不划算
* 更麻煩的是：某些指令需要**存取記憶體不只一次**（例如 fetch 指令本身 + 讀寫資料）

#### 1.2 Single-Cycle 的三大問題
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/bea44b29-bc18-480a-bd45-e72534c8bd78" />

* **不合理（Contrived）**：所有指令都被迫跟最慢的指令一樣慢
* **沒效率（Inefficient）**：
  * 所有指令都跑最慢指令的速度
  * 硬體必須依照「最壞情況」平行準備好所有可能用到的運算資源
  * 若某資源在一個指令週期中會被用到兩次以上，就得複製一份（浪費硬體）
* **不易優化**：無法針對常見指令做優化，因為永遠得優化最壞情況（worst case）

---

### 2. 微架構設計三大原則 (Design Principles)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/02562d48-bbcf-4e73-9b2e-48dea28d7ad3" />

* **Critical path design（關鍵路徑設計）**
  * 找出並縮短最長的組合邏輯延遲
  * 若路徑太長，可拆成多個 cycle 執行

* **Bread and butter design（常見情況設計）**
  * 把時間與資源花在「真正重要、常發生」的情況上
  * 區分 common case 與 uncommon case

* **Balanced design（平衡設計）**
  * 讓指令/資料流通過硬體元件時保持平衡
  * 消除瓶頸：硬體資源要配合實際工作量，而非過度配置

> Single-cycle 架構在這三個原則上表現都不好：critical path 被最慢指令拖累、無法針對 common case 優化、資源分配也不平衡（例如需要三個 adder、兩個記憶體）。

**延伸：系統設計的通用哲學**

* 這些原則不只適用電腦架構，也適用於建築、橋樑、產品設計、安全系統等
* 引用 Frank Lloyd Wright：「architecture 應該基於原則（principle），而非先例（precedent）」
* 核心系統設計原則：**Keep it simple**（愛因斯坦：「凡事應盡量簡化，但不能過simplify」）

---

### 3. Multi-Cycle Microarchitecture（多週期微架構）

#### 3.1 核心目標與概念
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b7e8ca5d-b95e-4a32-91f8-a57a4c1c40cd" />

* **目標**：讓每條指令只花費「它真正需要」的時間，而非全部看齊最慢指令
* **作法**：
  * Clock cycle time 與「指令處理時間」脫鉤，各自獨立決定
  * 每條指令依需求走過不同數量的 clock cycle（多次 state transition）
  * 不同指令會經過不同的狀態路徑（states）

#### 3.2 理論基礎：AS → AS'
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/32d6e7b0-04d5-4d59-9131-38d73c6f1453" />

* ISA 定義的是一個抽象有限狀態機：`State = programmer-visible state`，`Next-state logic = 指令執行的定義`
* 從 ISA 角度看，指令執行只有「開始狀態 AS」與「結束狀態 AS'」，中間沒有「中繼狀態」
* Microarchitecture 則可以選擇：
  * **Choice 1**（single-cycle）：`AS → AS'`，一個 clock cycle 內完成轉換
  * **Choice 2**（multi-cycle）：`AS → AS+MS1 → AS+MS2 → AS+MS3 → AS'`，透過多個 clock cycle 逐步轉換，中間可以有「programmer-invisible state（MS）」來加速


#### 3.3 Multi-Cycle 的優缺點
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/26b9d609-c340-4326-931e-9f7927f6dc69" />

**優點**

* **Critical path**：可獨立持續縮短關鍵路徑，不受限於任何指令的最壞處理時間
* **Common case**：可針對「重要、常見」的指令去優化其所需的狀態數
* **Balanced**：不需要提供超過實際需求的資源
  * 一個指令若需要重複使用某資源多次，不需要重複建置該資源多份
  * 可重複利用（reuse）昂貴的硬體元件

**缺點**

* 每個 clock cycle 結束時，都要把中間結果存起來 → 需要額外的微架構暫存器（硬體成本）
* Register 的 setup/hold time（sequencing overhead）在一條指令中會被重複支付多次
* **並行性受限（Limited concurrency）**：任何時刻，只有機器的一小部分在真正工作

#### 3.4 LC-3 Multi-Cycle 範例（Review）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2d780c60-04f6-4e82-9332-fbf18fd3d4ce" />

* LC-3 多週期資料路徑比 single-cycle 多了「額外的暫存器（extra registers）」，用來在跨 cycle 間保存中間結果
* 控制由一個 **Finite State Machine (FSM)** 負責，逐狀態 (state) 產生控制訊號：
  * State 1：assert `GatePC`、`LD.MAR`，PCMUX 選擇 `+1`，assert `LD.PC`
  * State 2：`MDR` 被載入指令內容
  * State 3：assert `GateMDR`、`LD.IR`
  * State 4：依 opcode 決定下一個狀態
  * ...一路到 State 63（例如 JMP 把暫存器值載入 PC）
  * 完整狀態圖參考 Patt & Patel Appendix C

#### 3.5 效能分析公式（Performance Analysis）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9fd00286-e299-4444-a853-fe24269bc9f1" />

* 單一指令執行時間：`{CPI} x {clock cycle time}`（CPI = Cycles Per Instruction）
* 整個程式執行時間：
  * `Σ 每條指令的 {CPI} x {clock cycle time}`
  * 或簡化為：`{指令數} x {平均 CPI} x {clock cycle time}`

| 架構 | CPI | Clock cycle time |
|---|---|---|
| Single-cycle | `= 1`（固定） | 長（被最慢指令拖累） |
| Multi-cycle | 每條指令不同（平均 CPI 越小越好） | 短 |

> Multi-cycle 架構多了一個自由度：CPI 與 clock cycle time 可以「各自獨立優化」，這是它比 single-cycle 更有彈性的關鍵。

---

[回目錄](#toc)

---
<a id="m09d21"></a>

## 2026 年 9 月 21 日

## 今日進度：
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L11](https://www.youtube.com/watch?v=7EiYH010rf4&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=14)


## 關鍵知識/詞彙：
### Multi-Cycle Microarchitecture（多週期微架構）

#### 核心目標與概念

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/dfcb5216-dbce-4ab7-858a-6233c5991575" />


* **目標**：讓每條指令只花費「它真正需要」的時間，而非全部看齊最慢指令
* **作法**：
  * Clock cycle time 與「指令處理時間」脫鉤，各自獨立決定
  * 每條指令依需求走過不同數量的 clock cycle（多次 state transition）
  * 不同指令會經過不同的狀態路徑（states）

#### 理論基礎：AS → AS'

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e479c736-864d-41da-b0dc-d14343c94d33" />


* ISA 定義的是一個抽象有限狀態機：`State = programmer-visible state`，`Next-state logic = 指令執行的定義`
* 從 ISA 角度看，指令執行只有「開始狀態 AS」與「結束狀態 AS'」，中間沒有「中繼狀態」
* Microarchitecture 則可以選擇：
  * **Choice 1**（single-cycle）：`AS → AS'`，一個 clock cycle 內完成轉換
  * **Choice 2**（multi-cycle）：`AS → AS+MS1 → AS+MS2 → AS+MS3 → AS'`，透過多個 clock cycle 逐步轉換，中間可以有「programmer-invisible state（MS）」來加速

#### Multi-Cycle 的優缺點

**優點**

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/22fb7d47-0269-4ea1-9f5b-19c5611794c7" />


* **Critical path**：可獨立持續縮短關鍵路徑，不受限於任何指令的最壞處理時間
* **Common case**：可針對「重要、常見」的指令去優化其所需的狀態數
* **Balanced**：不需要提供超過實際需求的資源
  * 一個指令若需要重複使用某資源多次，不需要重複建置該資源多份
  * 可重複利用（reuse）昂貴的硬體元件

**缺點**

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8e1cb30c-1afe-4d96-acc2-12720bee87a3" />


* 每個 clock cycle 結束時，都要把中間結果存起來 → 需要額外的微架構暫存器（硬體成本）
* Register 的 setup/hold time（sequencing overhead）在一條指令中會被重複支付多次
* **並行性受限（Limited concurrency）**：任何時刻，只有機器的一小部分在真正工作

#### LC-3 Multi-Cycle 範例（Review）

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/31553b76-f5e2-43ad-8b60-b6e6e201326f" />


* LC-3 多週期資料路徑比 single-cycle 多了「額外的暫存器（extra registers）」，用來在跨 cycle 間保存中間結果
* 控制由一個 **Finite State Machine (FSM)** 負責，逐狀態 (state) 產生控制訊號：
  * State 1：assert `GatePC`、`LD.MAR`，PCMUX 選擇 `+1`，assert `LD.PC`
  * State 2：`MDR` 被載入指令內容
  * State 3：assert `GateMDR`、`LD.IR`
  * State 4：依 opcode 決定下一個狀態
  * ...一路到 State 63（例如 JMP 把暫存器值載入 PC）
  * 完整狀態圖參考 Patt & Patel Appendix C

#### 效能分析公式（Performance Analysis）

* 單一指令執行時間：`{CPI} x {clock cycle time}`（CPI = Cycles Per Instruction）
* 整個程式執行時間：
  * `Σ 每條指令的 {CPI} x {clock cycle time}`
  * 或簡化為：`{指令數} x {平均 CPI} x {clock cycle time}`

| 架構 | CPI | Clock cycle time |
|---|---|---|
| Single-cycle | `= 1`（固定） | 長（被最慢指令拖累） |
| Multi-cycle | 每條指令不同（平均 CPI 越小越好） | 短 |

> Multi-cycle 架構多了一個自由度：CPI 與 clock cycle time 可以「各自獨立優化」，這是它比 single-cycle 更有彈性的關鍵。

---

### 動手打造 Multi-Cycle Datapath（以 MIPS 為例）

#### 出發點：以 `lw` 指令拆解流程

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/73eaacb8-e0a9-4fd4-98c9-559d33df0e28" />


`lw $t0, 0x20($t1)` 需要依序做：

1. 從記憶體讀取指令
2. 讀取 `$t1` 的暫存器值
3. 把立即值（0x20）加上暫存器值，計算出記憶體位址
4. 讀取該位址的記憶體內容
5. 把讀到的內容寫回 `$t0`

#### 逐步建構資料路徑（每一步對應一個 clock cycle）

* **Step 1（Fetch）**：所有指令共用；用 `IRWrite` 把記憶體讀出的指令寫入 Instruction Register
  
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a315a8a2-181f-4a20-85ba-6f3f5e0834ea" />


* **Step 2（lw 讀暫存器）**：用 Instruction[25:21] 選 rs，讀出到 A
  
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/cab94a57-dfb6-4ce4-ab85-f98f0e50872d" />


* **Step 3（lw 立即值）**：Instruction[15:0] 經過 Sign Extend 得到 `SignImm`
  
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/757da14a-3151-49f2-86e3-c2ef1b943f88" />


* **Step 4（lw 計算位址）**：ALU 計算 `A + SignImm`，結果存入 `ALUOut`
  
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/382b505d-87d6-483b-9629-b6a9545d5ded" />


* **Step 5（lw 記憶體讀取）**：關鍵優化 —— **用同一個記憶體**，透過 `IorD` 訊號在不同 cycle 分別做「讀指令」與「讀資料」
  
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/615e4608-8a02-465f-b8ad-c59be5d4da8a" />


* **Step 6（lw 寫回暫存器）**：把記憶體讀出的資料寫回 Register File
  
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/be12060a-cc00-47b1-b195-e4d12212c638" />


* **Step 7（PC 遞增）**：關鍵優化 —— **用同一個 ALU**，透過 `ALUSrcA` / `ALUSrcB` 在不同 cycle 分別做「PC+4」與「位址計算」
  
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e8c7ba61-bf69-487c-ad98-c2221ad44b1a" />



#### 其他指令共用同一個 datapath

* **sw**：把 rt 的值寫入記憶體（`MemWrite`）
  
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f8f80b2e-68c9-45d4-b493-62cc4fc30138" />


* **R-type**：從 rs、rt 讀值 → ALU 運算 → 結果寫回 **rd**（而非 rt，用 `RegDst` 控制），資料來源是 ALUOut（`MemtoReg` 控制）
  
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0d3ac516-3a09-4ad6-877f-085e3fcdc6be" />


* **beq**：計算 `Target = (SignImm << 2) + (PC+4)`；用 `Zero` 訊號判斷是否相等，`Branch` / `PCSrc` 決定是否跳轉
  
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/142f7420-16c0-4f8b-b229-836ff28c5aa3" />


#### Multi-Cycle 最終達成的資源精簡

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/08743148-496b-42b2-a7df-9b27d1617c9c" />


| 資源 | Single-cycle 需求 | Multi-cycle 優化後 |
|---|---|---|
| 記憶體 | 指令記憶體 + 資料記憶體，共 2 個 | 只需 **1 個**（不同 cycle 分時使用） |
| ALU / adder | ALU + PC adder + Branch adder，共 3 個 | 只需 **1 個 ALU**（分時複用） |
| Clock cycle time | 被最慢指令（如 lw）拖累 | 可獨立設定，簡單指令可以更快完成 |

---

### Multi-Cycle 控制邏輯（Control Unit / FSM）

#### 控制單元的結構

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/bd2f7258-5197-470b-8ad0-95e9e63898e9" />


* **Control Unit** = Main Controller (FSM) ＋ ALU Decoder
* Main Controller 依 Opcode 產生一整組控制訊號：`MemtoReg`、`RegDst`、`IorD`、`PCSrc`、`ALUSrcB`、`ALUSrcA`、`IRWrite`、`MemWrite`、`PCWrite`、`Branch`、`RegWrite`
* ALU Decoder 依 `Funct` 產生 `ALUControl`，供 ALU 選擇實際運算（如 ADD、SUB、AND...）

#### 各指令對應的 FSM 狀態（State）路徑


| 狀態 | 適用情況 | 這個 state 做的事 |
|---|---|---|
| S0: Fetch | 所有指令 | `IorD=0`、`ALUSrcA=0`、`ALUSrcB=01`、`ALUOp=00`、`PCSrc=0`、`IRWrite`、`PCWrite`（PC ← PC+4） |

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/267e916b-44a3-4c15-81b8-54f42f9daead" />


| 狀態 | 適用情況 | 這個 state 做的事 |
|---|---|---|
| S1: Decode | 所有指令 | 讀暫存器、同時計算分支目標位址（`ALUSrcB=11`） |

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/15c7f2bb-dc35-4272-99d0-1d2599c0320a" />


| 狀態 | 適用情況 | 這個 state 做的事 |
|---|---|---|
| S2: MemAdr | lw / sw | `ALUSrcA=1`、`ALUSrcB=10`：計算 `base + offset` 記憶體位址 |

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/fee69de9-455c-4506-84d9-fd7fece03f48" />


| 狀態 | 適用情況 | 這個 state 做的事 |
|---|---|---|
| S3: MemRead | lw | `IorD=1`：讀取記憶體到 MDR |
| S4: MemWriteback | lw | `RegDst=0`、`MemtoReg=1`、`RegWrite`：把讀到的資料寫回暫存器 |

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0f059b7e-3e2d-45fc-a1cd-9f89980b2e56" />


| 狀態 | 適用情況 | 這個 state 做的事 |
|---|---|---|
| S5: MemWrite | sw | `IorD=1`、`MemWrite`：把資料寫入記憶體 |
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/472e84f1-8a73-4853-9b53-da1641a5cdbc" />


| 狀態 | 適用情況 | 這個 state 做的事 |
|---|---|---|
| S6: Execute | R-type | `ALUSrcA=1`、`ALUSrcB=00`、`ALUOp=10`：執行 ALU 運算 |
| S7: ALU Writeback | R-type | `RegDst=1`、`MemtoReg=0`、`RegWrite`：把結果寫回 rd |
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9dcd5a3a-30de-46bd-8a57-9a81e2604bc8" />


| 狀態 | 適用情況 | 這個 state 做的事 |
|---|---|---|
| S8: Branch | beq | `ALUSrcA=1`、`ALUSrcB=00`、`ALUOp=01`、`PCSrc=1`、`Branch`：條件跳轉 |
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/baacb159-9a59-49ac-8e6d-8fdfcbe02557" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9db096bc-5977-4b30-ba04-50e3feae0812" />


| 狀態 | 適用情況 | 這個 state 做的事 |
|---|---|---|
| S9 / S10: ADDI Execute / Writeback | addi | 類似 R-type，但 `RegDst=0`（寫回 rt，不是 rd） |
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b971307e-cc30-4186-ad3b-62643a128cda" />



| 狀態 | 適用情況 | 這個 state 做的事 |
|---|---|---|
| S11: Jump | j | `PCSrc=10`、`PCWrite`：無條件跳轉 |
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/dcdada2a-70b9-444f-99ef-06a377dcd24b" />


> 重點觀察：**S0（Fetch）與 S1（Decode）是所有指令共用的**，之後才依 opcode 分岔到不同的狀態路徑；不同指令用的 cycle 數不同（例如 jump 只需 2 個 state，lw 需要 5 個）。

#### 若記憶體存取超過一個 cycle 怎麼辦？
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/fcd3ec96-1eb8-41e1-a322-2c5e921cba2d" />


* 停在同一個「memory access」state，直到記憶體回傳資料為止
* 需要一個「Memory Ready？」訊號作為 control logic 的輸入，決定是否可以進入下一個 state

---

### 微程式控制 (Microprogrammed Control) — 以 LC-3b 為例

#### 起源

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/00960f6e-f517-493c-a938-a83612ef0b54" />


* Maurice Wilkes, *"The Best Way to Design an Automatic Calculating Machine"*, 1951
* 提出微程式化 (microcoded / microprogrammed) 機器的概念，是一種優雅（elegant）的多週期實作方式

#### 關鍵術語

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2ff0b8f1-5d1d-45db-acbe-d809f300cb11" />


| 術語 | 定義 |
|---|---|
| **Microinstruction（微指令）** | 對應某一個 state 的一整組控制訊號 |
| **Microsequencing（微定序）** | 決定下一個 state（及其對應微指令）的過程 |
| **Control store（控制儲存器）** | 儲存所有可能 state 的微指令的特殊記憶體 |
| **Microsequencer（微定序器）** | 決定下一個 clock cycle 要用哪一組控制訊號（即下一個 state） |


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8d170529-5244-48dc-8f17-8736eb44e7d5" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ddaa076e-0a5f-4f72-a9e3-4594196fbb4e" />


* LC-3b 範例：Control store 大小為 `2^6 x 35`，代表 64 個狀態，每個微指令 35 位元（其中 9 位元用於決定下一狀態的邏輯 `J, COND, IRD`，26 位元是實際控制訊號）
* Control store 用「狀態編號」作為位址，查表取得對應的微指令

#### 一個 clock cycle 內同時發生兩件事

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8f0d2906-2840-4a79-b3e0-e682f24116ed" />


1. 目前的微指令控制 datapath 進行資料處理
2. 目前的微指令同時決定「下一個 cycle 的微指令」

> Datapath 與 Microsequencer 是**並行運作**的。若改成「當下 cycle 才計算當下 cycle 的控制訊號」，會拉長 clock cycle time，所以才需要這種「提前決定下一狀態」的設計。

#### 微程式化控制的優點

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/cb43d63a-d911-4d69-8630-4ae75584f6cf" />


* **強大的抽象能力**：設計者只需要提供微指令序列，就能實作任意複雜的操作，不必更動硬體
* **易於擴充指令集**：
  * 新增指令只需修改 microcode
  * 複雜指令（如 x86 的 `REP MOVS`、多維陣列更新）可拆成一連串簡單的微指令
* **可事後更新機器行為**：

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/194ff21e-db08-4d7f-ad0a-b7ebfbcb78b7" />


  * 出貨後仍可修補（patch）有問題的指令實作
  * 歷史案例：IBM 370 Model 145（microcode 存於主記憶體，重開機可更新）、IBM System z、Burroughs B1700（甚至可在運作中更新 microcode）
  * 現代處理器仍常用 microcode patch 來修復硬體臭蟲（bug）

#### Semantic Gap 的轉換概念

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4911f126-c830-4658-bc94-9c38678d9c90" />


* 高階語言 (HLL) 與硬體之間存在「語意落差 (semantic gap)」
* 可以透過**硬體轉譯器（Microsequencer）**，把「複雜指令、複雜定址模式」的 ISA，轉譯成「簡單指令」的 implementation ISA
* Microinstruction 可視為一種「使用者不可見的 ISA (u-ISA)」

---

### 邁向 Pipelining 的前導：Multi-Cycle 的極限

#### Multi-Cycle 仍然存在的限制

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/47a65921-0cf8-451f-85dd-dbce3f9380e3" />


* **並行性依然有限（Limited concurrency）**
  * 指令處理的不同階段中，某些硬體資源是閒置的
  * 例如：指令在被 decode 或 execute 時，「Fetch」邏輯是閒置的
  * 例如：發生記憶體存取時，資料路徑的大部分是閒置的

#### 下一步構想：利用閒置硬體提升平行度

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/edec062f-bb43-460a-9466-3a467b4c5aae" />


* **目標**：提升平行度 → 提升指令輸出量（throughput），也就是單位時間內完成更多「工作」
* **核心想法**：當一條指令正在使用某些資源時，讓其他指令去使用目前閒置的資源
  * 當某指令在被 decode 時 → 同時 fetch 下一條指令
  * 當某指令在被 execute 時 → 同時 decode 下一條指令
  * 當某指令在存取記憶體（ld/st）時 → 同時 execute 下一條指令
  * 當某指令在把結果寫回暫存器時 → 同時讓下一條指令存取記憶體

> 這正是**Pipelining（管線化）**的核心概念：讓不同指令同時處於指令處理循環的不同階段（IF / ID / EX / MEM / WB），而不是像 multi-cycle 一樣一次只處理一條指令。投影片最後也提醒：實際實作管線化時，需要比這個簡化說明更謹慎地處理（例如資料相依、資源衝突等問題）。
---
### Pipelining 基本概念

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2c7657fc-d20c-4d9b-8741-ce138c2c1a03" />


* **系統性定義**：把指令處理循環切成幾個獨立的「stage（階段）」，確保每個 stage 都有足夠的硬體資源可以獨立處理一條指令；每個 stage 同時處理不同的指令（依照程式順序，相鄰指令進到相鄰的 stage）
* **好處**：提升指令處理的 throughput（吞吐量，即 `1/CPI`）
* **代價**：需要開始思考一些新問題（後面幾講會講：資料相依、控制相依等）

#### 直覺範例：4 個獨立的 ADD 指令

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/12555796-9988-45bf-9753-ded797e8a179" />


* **Multi-cycle（4 stage：F/D/E/W）**：每條指令都要跑完 4 個 cycle 才能開始下一條 → 每 4 cycle 完成 1 條指令
* **Pipelined（穩態 steady state）**：4 條指令幾乎重疊執行 → 穩態下每 1 個 cycle 就能完成 1 條指令
* 但緊接著的提問是：「人生真的有這麼美好嗎？」（後面課程會處理各種 pipeline hazard）

#### 洗衣店比喻（The Laundry Analogy）

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6f0f40dd-62bf-4cd5-bf56-1c23e52facaf" />


* 一次洗衣流程：洗衣機 → 烘衣機 → 摺衣服 → 收好，四個步驟依序相依，但**不同批衣物之間彼此互不相依**，且不同步驟不會搶用同一資源
* **不管線化**：一次只能處理一批，每批全部流程跑完才能開始下一批（例如每 120 分鐘 1 批）
* **管線化**：多批衣物同時處於流程的不同階段 → 穩態下吞吐量提升為原本的 4 倍（例如變成每 30 分鐘 1 批），且延遲（單批完成所需時間）不變，也沒有增加額外資源
* **實際情況（有瓶頸時）**：若某一步驟特別慢（例如烘衣機要 150 分鐘），**最慢的那個步驟會決定整體 throughput**（例如變成每 150 分鐘才能出 1 批）
* **解法**：把慢的那個資源複製一份（例如用 2 台烘衣機），就能把 throughput 恢復到接近理想值（例如每 30 分鐘 1 批）
---

### 理想管線化 (Ideal Pipeline) 的三個條件

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/87f242cb-f77d-4190-bd2f-b595660ae594" />


1. **重複相同的操作**：同一套操作重複套用在大量不同輸入上（如所有衣物都走一樣的流程）
2. **操作之間彼此獨立**：重複的操作之間沒有相依性
3. **可均勻切分的子操作**：處理過程可以被平均切成延遲相同、且不共用資源的子步驟

> 汽車生產線、洗衣都很符合這些條件，那「指令處理循環」符不符合呢？——這正是後面要探討的問題（答案：大致符合，但要小心處理例外情況）。

#### 理想管線化的吞吐量公式

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/fb7df87a-5fbb-461e-99d6-2b21e6d46b49" />


* 若原本整個組合邏輯處理時間為 `T`：不切分時 `Tput ≈ 1/T`
* 切成 2 段（各 T/2）：`Tput ≈ 2/T`
* 切成 3 段（各 T/3）：`Tput ≈ 3/T`
* 也就是說：**切成 k 段，理論上 throughput 可以提升到 k 倍**

#### 更真實的模型：多了 Register 延遲與成本

**Throughput（考慮 pipeline register 延遲 S）**

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7393120a-779d-490c-9a54-b2635fafbcd3" />


* 不管線化：`Tput = 1 / (T + S)`（`S` = register/sequential logic 的延遲）
* 管線化成 k 段：`Tput(k-stage) = 1 / (T/k + S)`
* 極限情況（每段只剩 1 個 gate delay）：`Tput(max) = 1 / (1 gate delay + S)`
* **重點**：Register 延遲會降低理論上的提升幅度（這是 stage 之間的 sequencing overhead），所以切越多段不代表 throughput 可以無限往上衝

**Cost（考慮 register 硬體成本 R）**

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/19c52415-a3c4-4d42-950f-b73b528331a0" />


* 不管線化：`Cost = G + R`（`G` = 組合邏輯的 gate 數量，`R` = register 成本）
* 管線化成 k 段：`Cost(k-stage) = G + R x k`
* **重點**：切越多段，需要越多組 pipeline register，硬體成本會上升（且此模型還沒算進「資源可能需要複製」的成本）

---

### 把 Pipelining 套用到指令處理循環

#### 把 Single-Cycle 資料路徑切成 5 個 Stage

沿用之前 single-cycle 的 datapath，切分成經典的 **5 級 pipeline**：

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/afe9e8aa-6645-4c07-9a8c-0a8d2f9dde74" />


| Stage | 全名 | 假設延遲 |
|---|---|---|
| IF | Instruction Fetch（指令擷取） | 200 ps |
| ID | Instruction Decode / Register file read（解碼與讀暫存器） | 100 ps |
| EX | Execute / Address calculation（執行/位址計算） | 200 ps |
| MEM | Memory access（記憶體存取） | 200 ps |
| WB | Write back（寫回） | 100 ps |

> 投影片特別提問：這樣切分正確嗎？為什麼是 5 個 stage 而不是 4 個或 6 個？邊界為什麼切在這裡？——這提示切分方式並非唯一答案，而是取決於實際延遲與硬體平衡。

#### Pipeline 吞吐量範例：lw 指令連續執行

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d9613525-bb4e-47e9-992e-734c611ece19" />


* 若把 5 個 stage 硬湊成同一個 clock cycle 長度（取最長的 stage，即 `200 ps` × 5 段概念），非管線化版本大約每 `800 ps` 才能完成一條指令（等於：每條指令都跑完整個 single-cycle 週期才能開始下一條）
* 管線化後，clock cycle 只需配合「最長的 stage」即可，多條 `lw` 指令重疊執行，理論上可以做到 **每 200 ps 完成一條指令**
* **但實際的 5-stage speedup 只有 4 倍，不是預期的 5 倍**
  * 原因：`ID/RF` 與 `WB` 這兩個 stage 實際延遲只有 `100 ps`，比 clock cycle（`200 ps`）短，等於有**半個 clock cycle 被浪費掉**（因為所有 stage 必須共用同一個、以最長 stage 為準的 clock cycle 長度）

#### Pipeline Register（管線暫存器）

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1929586f-aa27-400e-9358-1e6931db4d7e" />


* 在每個 stage 之間插入暫存器：`IF/ID`、`ID/EX`、`EX/MEM`、`MEM/WB`
* 這些暫存器負責把上一個 stage 算出的中間結果，保存下來傳給下一個 stage
* **關鍵前提**：沒有任何一個硬體資源會同時被超過一個 stage 使用（否則多條指令重疊執行時會互搶資源，出錯）

#### 管線運作示意（Illustrating Pipeline Operation）

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c296dac0-3d20-424a-aa1b-eee1ca722e36" />


**Operation View（以時間軸/指令為主軸）**

```
      t0   t1   t2   t3   t4   t5
Inst0 IF   ID   EX   MEM  WB
Inst1      IF   ID   EX   MEM  WB
Inst2           IF   ID   EX   MEM  WB
Inst3                IF   ID   EX   MEM  WB
Inst4                     IF   ID   EX   MEM ...
```

* 隨著時間推進，越來越多條指令同時「掛」在管線的不同 stage 上，直到進入 **steady state（穩態，管線滿載）**

**Resource View（以硬體資源為主軸）**

* 換個角度看：固定看 `IF` 這個硬體資源，會發現它在 t0 處理 `I0`，t1 處理 `I1`，t2 處理 `I2`……一路持續不間斷地處理新進來的指令
* 同理，`ID`、`EX`、`MEM`、`WB` 各自的硬體資源也都在穩態下被連續不斷使用，而不是像 multi-cycle 一樣大部分時間閒置

#### 管線化的 Pipelined Operation 實例（lw / sub）

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f2a4b85b-381c-4735-a65d-e77d30142420" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/83ff83e2-ef8c-4343-bcde-618de4b3ec9c" />


* 用 `lw $10, 20($1)` 接著 `sub $11, $2, $3` 為例，展示兩條指令如何在時間軸上交錯地經過 `IF → ID → EX → MEM → WB` 五個 stage
* 每個 clock cycle，管線暫存器把該 stage 算好的資料鎖住並往下一個 stage 傳遞
* 投影片再次提問：「人生真的有這麼美好嗎？」——暗示這種理想情況忽略了指令之間可能存在的相依性問題（留給後續課程處理，例如資料危障 data hazard）

---

### Pipeline 中的控制訊號 (Control Signals)

#### Control Points 與 Single-Cycle 相同

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2570da5f-0d15-4ce3-b30e-7864b20a72f0" />


* Pipeline 版本的資料路徑，其**控制點（control points）跟 single-cycle datapath 完全一樣**
  * 例如：`RegWrite`、`MemWrite`、`MemRead`、`MemtoReg`、`ALUSrc`、`ALUOp`、`RegDst`、`Branch`、`PCSrc` 等訊號都還在，只是分佈到不同 stage 執行

#### 什麼時候該產生這些控制訊號？

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/27df958b-0764-4f3e-a01c-d3bbfc00b08f" />


同一條指令所需要的控制訊號跟 single-cycle 一樣，但**在管線化架構下，這些訊號要在不同的 clock cycle 才會真正被用到**（因為指令會依序流過不同 stage）。有兩種做法：

* **做法一**：跟 single-cycle 一樣，在 Decode 階段一次把所有控制訊號解出來，然後把這些訊號**沿著管線暫存器一路往後傳，直到被對應的 stage 用到為止**
* **做法二**：只把「必要的指令欄位（instruction word / field）」往後傳，讓每個 stage（或前一個 stage）**各自在當下才做局部解碼**

> 投影片直接拋出問題讓學生思考：「哪一種做法比較好？」——這是課堂上留下的思考題，後續應該會在課程中討論兩種做法的取捨（例如硬體複雜度 vs. 訊號傳遞路徑長度）。

#### Pipelined Control Signals（實作示意）

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ff48f790-0f44-4239-9991-4bf93cd50c80" />


* 從投影片的資料路徑圖可以看出：控制訊號同樣是先由 Control Unit 依 Opcode 解碼產生，接著隨著 `IF/ID → ID/EX → EX/MEM → MEM/WB` 這些管線暫存器，逐級被「搬運」到它們真正要發揮作用的 stage
  * 例如 `RegWrite`、`MemtoReg` 這種要到最後 WB 階段才用到的訊號，必須一路被暫存器保留、傳遞過 EX 與 MEM 階段，才能在 WB 階段生效
  * `Branch`、`MemWrite`、`MemRead` 則是在 EX/MEM 階段附近就會用到

---
### Single-Cycle vs Multi-Cycle vs Pipeline 比較

#### 直覺理解：做漢堡比喻

假設做一個漢堡需要三個步驟：**烤肉 → 夾生菜 → 包裝**。

* **Single-Cycle**：一次只做一顆，而且規定所有步驟必須在「同一個時間單位」內一次做完、一氣呵成。不管是陽春漢堡還是複雜漢堡，都用「最複雜那款」所需的時間去做，所以簡單的漢堡也會被拖慢。
* **Multi-Cycle**：一次只做一顆，但允許把製作過程拆成好幾個小階段（cycle）。每個階段做完就把半成品「記錄」下來，交給下一階段接手，直到這顆漢堡完全做完才開始下一顆。陽春漢堡步驟少，可以提早做完；複雜漢堡才需要走完全部步驟。
* **Pipeline**：找多個人分工組成生產線（例如小明烤肉、小華夾菜、小美包裝）。小明烤完第一顆的肉馬上交給小華，同時自己開始烤第二顆的肉——多顆漢堡同時卡在生產線的不同階段上，整體出餐速度大幅提升。

> **核心差異一句話**：Single-cycle 沒有跨 cycle 接力，所以不需要暫存器；Multi-cycle 有跨 cycle 接力，但同一時刻永遠只有一顆漢堡在被處理（無並行）；Pipeline 則是讓多顆漢堡同時處於生產線的不同階段（有並行）。

---

#### 詳細比較表

| 比較項目 | Single-Cycle | Multi-Cycle | Pipeline |
|---|---|---|---|
| **一次處理幾條指令** | 1 條，且必須在 1 個 cycle 內完全做完 | 1 條，但拆成多個 cycle（state）依序執行 | 多條同時進行，各自卡在不同 stage |
| **CPI（每指令週期數）** | 固定 `= 1` | 依指令不同（如 Jump 只需 2 個 state，lw 需要 5 個） | 理想狀態下趨近 `1`（穩態時每 cycle 完成一條指令） |
| **Clock cycle time** | 長，被**最慢的指令**（如 lw）拖累 | 短，可獨立於指令處理時間設計 | 短，取決於**最長的那個 stage** |
| **需不需要暫存器記錄中間結果** |  不需要（一次做完，沒有「留到下個 cycle」的半成品） |  需要（micro-architectural register，接住上一 cycle 留下的半成品） |  需要（Pipeline Register：`IF/ID`、`ID/EX`、`EX/MEM`、`MEM/WB`），還要讓不同指令彼此不打架 |
| **硬體資源需求** | 高：需重複配置資源（如 3 個 adder、2 個記憶體），因所有動作要在同一 cycle 內平行完成 | 低：資源可跨 cycle 重複使用（reuse），例如只需 1 個 ALU、1 個記憶體 | 中：每個 stage 需要獨立資源（不可共用），但不像 single-cycle 那樣重複到極端 |
| **並行性 (Concurrency)** | 無：同一時刻只有一條指令在被處理，且沒有分階段 | 有限：同一時刻仍只有一條指令在被處理，其餘硬體閒置 | 高：不同指令同時佔用不同 stage，充分利用原本閒置的硬體 |
| **控制方式** | 純組合邏輯，依 opcode 直接產生所有訊號 | FSM（有限狀態機）依 state 逐步產生控制訊號；可用 microprogrammed control（control store）實作 | 控制點跟 single-cycle 相同，但訊號要跟著指令沿 pipeline register 往後傳，在對應 stage 才生效 |
| **主要優點** | 設計直觀簡單 | Critical path 可獨立優化、資源利用平衡、常見指令可加速 | Throughput 大幅提升（`1/CPI` 高），硬體利用率最高 |
| **主要缺點** | Clock cycle 被最慢指令拖累，硬體浪費嚴重 | 每個 cycle 都要付出暫存的額外開銷（sequencing overhead）；並行性仍有限 | 需處理 Hazard（資料相依、控制相依），設計複雜度最高；理論加速比會被 pipeline register 延遲打折 |
| **速度瓶頸決定者** | 全部指令中**最慢的那一條** | 全部指令中**需要最多 state 的那一條** | Pipeline 中**延遲最長的那個 stage** |
| **典型範例** | LC-3 / MIPS single-cycle datapath | LC-3 FSM 實作、Wilkes 提出的 microprogrammed machine | 經典 5-stage MIPS pipeline（IF-ID-EX-MEM-WB） |

---

#### 三者的演進邏輯

1. **Single-cycle 的問題**：所有指令都要遷就最慢的那一條，硬體資源也浪費（要重複準備多份）
2. **Multi-cycle 的解法**：把指令拆成多個 cycle，資源可以重複使用、簡單指令能提早結束——但代價是同一時刻仍然只能處理一條指令，其餘硬體閒置
3. **Pipeline 的解法**：既然 multi-cycle 大部分硬體都在閒置，那就讓「不同指令」同時佔用「目前閒置的部分」，用重疊執行的方式把 throughput 推向理論極限——但也因此引入了新問題：**Hazard**（資料相依 / 控制相依），這是接下來課程 Issues in Pipelining 要處理的重點。

[回目錄](#toc)

---
<a id="m09d22"></a>

## 2026 年 9 月 22 日

## 今日進度：
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L12](https://www.youtube.com/watch?v=EkLmDhThlQc&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=15)


## 關鍵知識/詞彙：

### Pipelined Datapath and Control Logic
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/bed8f539-9560-4e20-9858-9be58618c946" />

* **Pipelined Datapath Design**
  * **Single-Cycle Datapath**: 從單一週期資料路徑 (`Single-Cycle Datapath`) 開始設計。
  * **Break Down into Stages**: 決定如何將資料路徑劃分為數個階段 (`Stages`)。
  * **Add Pipeline Registers**: 加入管線暫存器 (`Pipeline Registers`) 用以分隔各個階段。
  * **Data Signal Propagation**: 將資料訊號傳遞至需要該訊號的階段。
  * **Correct Stage Action**: 確保在正確的階段執行正確的操作。
    * **Cross-Stage Wires**: 跨越階段邊界的連線 (`Wires`) 必須謹慎處理。

* **Pipelined Control Logic Design**
  * **Single-Cycle Control**: 從單一週期的控制訊號與控制邏輯開始設計。
  * **Control Signal Propagation**: 將各個控制訊號逐步傳遞至需要該訊號的特定階段。
    * **Extend Pipeline Registers**: 必須擴展管線暫存器 (`Pipeline Registers`) 以一併儲存並傳遞控制訊號。

* Example
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/09656958-2c7a-4b9c-a1ad-7d750753429b" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/eb399889-52eb-4f3a-9274-41239f8870ca" />

---
### Basic Pipelined Processor
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6f790b2b-00bd-478a-acf1-0ffff9666848" />

* **Pipeline Structure Overview**
  * **Five Stages**: 架構包含取指 (`Fetch`), 解碼 (`Decode`), 執行 (`Execute`), 記憶體 (`Memory`), 寫回 (`Writeback`) 五個管線階段。
  * **Control Signal Pipeline**: 控制單元 (`Control Unit`) 在解碼階段產生控制訊號，並隨指令在管線暫存器間逐級傳遞（標示字尾 `D`, `E`, `M`, `W`）。
  * **Datapath Separation**: 透過管線暫存器分隔各個階段，確保資料與控制訊號在正確的時間點同步傳送。

* **Key Design Issues**
  * **Handling Dependent Instructions**: 如何處理前後指令之間存在相依性 (`Dependent Instructions`) 的狀況。
  * **Multi-Cycle Memory Access**: 如何處理需要多個時脈週期才能完成存取的記憶體 (`Multi-Cycle Memory Access`)。

---
### Instruction Pipeline: Not An Ideal Pipeline
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/44ba05ee-63df-4813-910b-51c61017ab72" />

* **Identical Operations... NOT!**
  * **Different Instruction Needs**: 不同的指令並不需要相同的管線階段 (`Pipe Stages`)。
  * **External Fragmentation**: 強迫不同指令經過相同的階段會導致外部碎片 (`External Fragmentation`)，使得某些階段在處理特定指令時處於閒置狀態。

* **Uniform Suboperations... NOT!**
  * **Unequal Stage Latency**: 不同的管線階段具有不同的延遲時間 (`Latency`)。
  * **Internal Fragmentation**: 強迫所有階段由相同的時脈週期 (`Clock Cycle Time`) 控制會產生內部碎片 (`Internal Fragmentation`)，較快的階段仍須消耗完整的週期時間。

* **Independent Operations... NOT!**
  * **Inter-Instruction Dependencies**: 指令之間並非完全獨立 (`Not Independent`)。
  * **Pipeline Stalls**: 必須偵測並解決指令之間的相依性以確保結果正確，這會導致管線停頓 (`Pipeline Stalls`)。

---
### Issues in Pipeline Design
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5674b45c-c180-4be6-8541-74abbe593a52" />

* **Balancing Work in Pipeline Stages**
  * **Stage Division**: 決定劃分多少個階段 (`Stages`) 以及每個階段所執行的操作。

* **Maintaining Pipeline Flow**
  * **Disruption Handling**: 在面對打亂流程的事件時，維持管線正確 (`Correct`)、持續運作 (`Moving`) 與填滿 (`Full`)。
  * **Handling Dependences**: 處理指令間的資料相依 (`Data`) 與控制相依 (`Control`) 問題。
  * **Handling Resource Contention**: 處理硬體資源爭用 (`Resource Contention`)。
  * **Handling Long-Latency Operations**: 處理高延遲或多週期 (`Multi-Cycle`) 運算。

* **Handling Exceptions and Interrupts**
  * **System Events**: 處理例外 (`Exceptions`) 與中斷 (`Interrupts`) 機制。

* **Advanced Pipeline Optimization**
  * **Improving Throughput**: 透過最小化管線停頓 (`Minimizing Stalls`) 來提升吞吐量 (`Throughput`)。

---
### Causes of Pipeline Stalls
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/135c4e51-0270-45d9-9333-0c9b83eaa775" />

* **Definition of Stall**
  * **Pipeline Stopped**: 停頓 (`Stall`) 是指管線停止繼續運作或推進的狀態 (`A condition when the pipeline stops moving`)。

* **Resource Contention**
  * **Hardware Conflict**: 多個指令同時爭用相同的硬體資源 (`Resource contention`)。

* **Dependences Between Instructions**
  * **Data Dependences**: 指令之間的資料相依性 (`Data`)。
  * **Control Dependences**: 指令之間的控制相依性 (`Control`)。

* **Long-Latency Operations**
  * **Multi-Cycle Operations**: 高延遲或需要多個週期才能完成的運算操作 (`Long-latency multi-cycle operations`)。

---
### Dependences and Their Types
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c1520d90-e438-420a-9e2b-6422890f3d17" />

* **Terminology**
  * **Alternative Names**: 也被稱為相依性 (`dependency`)，或較不理想的稱呼冒險 (`hazard`)。

* **Core Concept**
  * **Ordering Requirements**: 相依性決定了指令之間的執行順序需求 (`ordering requirements`)。

* **Two Main Types**
  * **Data Dependence**: 資料相依性 (`Data dependence`)。
  * **Control Dependence**: 控制相依性 (`Control dependence`)。

* **Resource Contention**
  * **Resource Dependence**: 資源爭用 (`Resource contention`) 有時也被稱為資源相依性 (`resource dependence`)。
  * **Program Semantics Difference**: 然而，這並非由程式語意 (`program semantics`) 所本質決定，因此會將其分開處理。

---

### Handling Resource Contention
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c00d4ad8-4cc0-40c8-836f-de63b6173814" />

* **資源爭用發生原因**
  * **Hardware Conflict**: 當不同管線階段 (`Stages`) 的指令，在同一個時脈週期爭用相同的實體硬體資源時發生。

* **解決方案 1：硬體層級 - 直接消除衝突**
  * **Resource Duplication**: 透過增加硬體資源數量或提升其吞吐量，徹底解決競爭問題。
  * **Harvard Architecture**: 分離指令與資料快取 (`I-Cache` / `D-Cache`)，避免取指與記憶體存取階段互相干擾。
  * **Multi-Porting**: 替記憶體或暫存器加入多個存取埠 (`Multi-port`)，支援同時讀寫。

* **解決方案 2：控制層級 - 偵測衝突並實施停頓**
  * **Stall Mechanism**: 當硬體資源無法複製時，透過控制邏輯偵測衝突，並強制暫停 (`Stall`) 其中一個階段。
  * **Priority Policy**: 需決定暫停順序（通常優先讓較早進入管線的舊指令執行，暫停新指令）。
  * **Single-Port Bottleneck**: 例如暫存器檔案 (`Register File`) 僅有單一讀寫埠時，同時發生讀寫就必須透過停頓來排隊。

* Example
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f01616d2-53dd-47f1-9785-4be018faa0a3" />

---
### Data Dependences
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/057f4425-0fda-4479-b781-a7ae0fc9e6df" />

* **Data Dependence Types**
  * **Flow Dependence (RAW)**: 真相依 (`True Data Dependence`)，即先寫後讀 (`Read After Write`)。後續指令必須等待前方指令將資料寫入後才能讀取。
  * **Anti Dependence (WAR)**: 反相依 (`Anti Dependence`)，即先讀後寫 (`Write After Read`)。後續指令寫入暫存器時，必須等待前方指令讀取完完畢，避免舊資料被覆蓋。
  * **Output Dependence (WAW)**: 輸出相依 (`Output Dependence`)，即先寫後寫 (`Write After Write`)。兩條指令同時寫入同一個暫存器，必須維持正確的順序以保留最後的寫入結果。

* **Impact on Pipelined Machine**
  * **Preserving Semantics**: 不論是哪一種相依性，管線處理器都必須保證程式執行的語意正確性 (`Program Semantics`)。
  * **True Dependence Bottleneck**: `Flow Dependence` 是真正存在資料傳遞關係的相依性，必須嚴格遵守，是造成管線停頓 (`Stalls`) 的主要原因。
  * **Architectural Register Limit**: `Anti Dependence` 與 `Output Dependence` 屬於假相依 (`False Dependence`)，其產生的根源是硬體的架構暫存器數量有限 (`Limited Architectural Registers`)，導致暫存器名稱被重複使用。

* Example
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ddb16c3e-1bb6-4250-b28e-3f572e2dd892" />


---
### How to Handle Data Dependencies
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ff380f1b-179d-46ac-a7c8-95e0bbc5dd79" />


* **Anti and Output Dependences Handling**
  * **Program Order Write-Back**: 反相依 (`WAR`) 與輸出相依 (`WAW`) 較容易處理，只要確保寫入操作僅在管線最後階段 (`Last Stage`) 執行，並嚴格遵循程式順序 (`Program Order`) 即可解決。

* **Six Fundamental Ways to Handle Flow Dependences**
  * **Stall and Wait**: 偵測到相依性後暫停管線，等待資料寫回暫存器檔案 (`Register File`)。
  * **Data Forwarding / Bypassing**: 偵測到相依性後，透過前傳機制 (`Forwarding/Bypassing`) 直接將資料送到需要的指令。
  * **Software Scheduling**: 由編譯器在軟體層級 (`Software Level`) 調整指令順序以消除相依，硬體完全無需偵測。
  * **Out-of-Order Execution**: 偵測到相依性後將其排開，優先執行其他不相依的獨立指令 (`Independent Instructions`)。
  * **Speculative Execution**: 預測所需的資料數值並進行投機執行 (`Speculative Execution`)，事後再驗證 (`Verify`) 正確性。
  * **Fine-Grained Multithreading**: 當遇到相依時直接切換執行其他執行緒的指令 (`Fine-Grained Multithreading`)，硬體同樣無需進行相依性偵測。

---
### RAW Dependence 與 Pipeline Stall 

#### 1. 先建立背景：什麼是 RAW（Read After Write）Dependence

* **RAW = 資料危障 (Data Hazard) 的一種**：後面的指令要「讀取」某個暫存器，但前面的指令還沒把值「寫入」該暫存器
* 在 5-stage pipeline（`IF → ID → EX → MEM → WB`）中：
  * **讀暫存器**發生在 `ID` 階段
  * **寫回暫存器**發生在 `WB` 階段
* 如果後面指令的 `ID` 發生在前面指令的 `WB` **之前**，就會讀到「還沒被更新」的舊值 → 這就是 RAW hazard

---

#### 2. RAW Dependence Handling —— 距離多遠才不會衝突？
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a88501e4-01b4-403c-ace8-510c65a99211" />


#### 這張投影片在問什麼

用一連串 `addi` 指令（後面的指令會用到前面指令算出來的暫存器 `ra`）為例，觀察：**當兩條有相依關係的指令之間相隔幾條指令時，才不會在 5-stage pipeline 裡發生衝突？**

#### 圖解重點

* 第 1 條指令：`addi ra, r-, -`（計算出 `ra` 的值，會在自己的 `WB` 階段才真正寫回）
* 後面接續的 4 條指令，都要讀取 `ra` 這個值：
  * 與第 1 條**只差 1 條指令**（緊接在後面）
  * 差 2 條
  * 差 3 條
  * 差 4 條
* 投影片用紅色爆炸符號標出：**只要後面指令的 `ID` 階段發生在第 1 條指令 `WB` 階段完成「之前」，就會撞在一起（衝突）**

#### 為什麼「差 1、2、3 條」都會衝突，但「差得夠遠」就不會？

以 cycle 時間軸來看（第 1 條指令 `WB` 發生在第 5 個 cycle）：

| 相隔幾條指令 | 該指令的 ID 階段落在第幾個 cycle | 此時第 1 條指令的 WB 完成了嗎？ | 結果 |
|---|---|---|---|
| 差 1 條 | 第 3 個 cycle | 還沒（要等到第 5 個 cycle） |  衝突 |
| 差 2 條 | 第 4 個 cycle | 還沒 |  衝突 |
| 差 3 條 | 第 5 個 cycle | **剛好同時**（若暫存器檔案支援「前半 cycle 寫入、後半 cycle 讀出」，勉強可以不衝突） |  臨界情況 |
| 差 4 條以上 | 第 6 個 cycle 以後 | 早就寫完了 |  不衝突 |

> **結論**：在沒有任何特殊硬體輔助（如 forwarding）的情況下，只要兩條有相依關係的指令**距離太近（通常是 3 條指令以內）**，就會發生 RAW hazard，必須想辦法處理，否則會讀到錯誤的舊值。

---

#### 3. Pipeline Stall —— 問題設定
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c7367909-0742-4343-a74b-c916e2e69f8c" />


#### 情境設定

* 指令 `i`：`rx ← ...`（會寫入 `rx`）
* 指令 `j`：`... ← rx`（要讀取 `rx`）
* 一開始 `dist(i, j) = 1`，代表 `j` 是緊接在 `i` **後面的下一條指令**（相隔最近、最容易撞在一起的情況）

#### 圖解重點

* `Insth`、`Insti`、`Instj`、`Instk`、`Instl` 依序進入 pipeline，每條都間隔 1 個 cycle 進入 `IF`
* 圖上用箭頭標出：**`Instj` 在 `t3` 這個 cycle 需要讀取 `rx`（ID 階段），但 `Insti` 真正把 `rx` 寫回去，是在更晚的 `WB` 階段**——時間點對不上，這就是圖中箭頭要凸顯的落差
* 圖上用紫色底色特別標出 `t3` 這一欄，代表這正是「危障被偵測到、必須採取行動」的那個關鍵 cycle

---

#### 4. Stall 具體怎麼做——Stop Upstream + Drain Downstream
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/26b6aa92-c77b-49ad-9a99-0da4e92862e4" />


**定義**：`Stall = 讓有相依關係的指令（dependent instruction）原地等待，直到它需要的來源資料真正可用為止`。具體做法分成兩步：

1. **Stop all up-stream stages（擋住上游）**：凍結 `Instj` 前面（program order 上排在它後面、但物理上在它「上游」尚未進入 pipeline 較深階段）的指令，讓它們**卡在原本的階段不能前進**
2. **Drain all down-stream stages（清空下游）**：在 `Instj` 原本該往下走的那些階段（`ALU → MEM → WB`）**插入空的 bubble**，讓下游階段暫時沒有真正的工作可做，等 `Instj` 真正準備好再流過去

#### 圖解對照（這張投影片實際發生的事）

| 指令 | 實際發生的狀況 |
|---|---|
| `Insti`（生產者） | 正常跑完 `IF → ID → ALU → MEM → WB`，`WB` 完成的那一刻，`rx` 才真正被寫入 |
| `Instj`（消費者） | `IF` 正常進行，但 `ID` 被**卡住重複 3 次**（灰底斜線的 `ID` 方塊）——代表這 3 個 cycle 它一直在等，沒有真的完成解碼；直到 `Insti` 的 `WB` 完成後的下一個 cycle，`Instj` 才真正完成 `ID`，箭頭正是從 `Insti` 的 `WB` 指向 `Instj` 真正生效的那個 `ID` |
| `Instk`、`Instl`（後面的指令） | 因為 `Instj` 卡在 `ID` 動不了，它們也被迫**卡在 `IF` 階段重複等待**（灰底斜線的 `IF` 方塊），不能提早擠進 `ID`——這就是「stop all up-stream stages」的實際樣子 |
| 紫色區塊（`t3~t5`） | 就是整個 stall 期間：這幾個 cycle 裡，`Instj`、`Instk`、`Instl` 都被凍結原地，直到紫色區塊結束才恢復正常前進 |

#### Bubble 插入後的效果：distance 被「拉長」了

* 原本 `dist(i, j) = 1`（`j` 緊接在 `i` 後面）
* 中間硬插入了 **3 個 bubble**（`i → bubble → bubble → bubble → j`）
* 結果等於**強迫把 `j` 往後推到「跟 `i` 相隔 4 條」的位置**才真正執行 `ID`：`dist(i, j) = 4`
* 這正好呼應第 2 節的結論——只要把距離「硬拉長到安全距離」，`WB` 就一定會在 `ID` 之前完成，衝突自然消失

#### 代價

* 每插入一個 bubble，就浪費一個 cycle 沒有真正做事 → **CPI 會大於 1**
* 原本理想管線化「每個 cycle 完成一條指令」的效果被打折扣
* Stall 的機制越簡單（不需要額外的資料傳遞線路），但效能損失也越直接

---

#### 三張投影片串起來看

* **Slide 1**：多近的相依關係會出事？（診斷問題——距離太近就衝突）
* **Slide 2**：抓出最極端的例子（`dist=1`），指出問題發生的確切 cycle
* **Slide 3**：具體怎麼解決——用 `stop upstream` + `drain downstream` 兩步驟插入 bubble，把危險的距離「硬拉長」到安全距離，代價是 CPI 上升

---
### Approaches to Dependence Detection (I) - Scoreboarding（記分板機制）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8aca5a8f-b86f-4313-b1f0-1a105c27b033" />

* **Scoreboarding 運作機制**
  * **Valid Bit 設定**: 暫存器檔案中的每個暫存器皆配置一個有效位元 (`Valid bit`)。
  * **寫入狀態標記**: 當指令準備對某個暫存器進行寫入操作時，會將該暫存器的 `Valid bit` 設為無效。
  * **Decode 階段檢查**: 指令進入解碼階段 (`Decode Stage`) 時，會檢查其所有來源與目的暫存器的 `Valid bit` 狀態：
    * 若全數為有效，代表沒有相依性，指令可繼續順暢執行。
    * 若任一為無效，代表存在相依性，指令必須強制停頓 (`Stall`)。

* 循環機制：

  	* 設為無效 (Valid = 0)：當有一筆指令準備要寫入某個暫存器時，系統把該暫存器標記為無效（意思是：「這裡面的舊資料已經過期，新資料還在計算中，後面的指令先別讀！」）。

	* 觸發停頓 (Stall)：後面想要讀取這個暫存器的指令，在解碼階段檢查到是 Valid = 0，就知道資料還沒好，必須停頓等待。

	* 重設為有效 (Valid = 1)：當前面那筆寫入指令順利算完，將新資料正式寫回 (Write-Back) 暫存器的那一瞬間，才會把 Valid bit 改回 1 (有效)。

    * 解除停頓與讀取：後面等待的指令看到變回 Valid = 1，就知道資料已經就緒，這時才能安全地讀取資料並繼續執行。

* **優點 (Advantage)**
  * **硬體開銷極低**: 架構設計非常簡單，每個暫存器僅需額外 1 個位元 (`1 bit per register`) 的硬體負擔。

* **缺點 (Disadvantage)**
  * **停頓機制過於保守**: 無法精確區分相依性類型，只要觸發任何種類的相依性都會引發停頓，無法僅針對真正的流程相依 (`Flow dependence`) 做精細化處理。

---
### Approaches to Dependence Detection (II) - Combinational Logic
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/39bf262f-afd9-4e04-8534-2f18ee11de8f" />

* **組合邏輯偵測機制 (Combinational Dependence Check Logic)**
  * **即時暫存器比對**: 透過專用的組合邏輯電路，檢查解碼階段 (`Decode stage`) 指令的來源暫存器，是否會被位於後續管線階段 (`Later stages`) 的指令寫入。
  * **判定與處理**:
    * **存在相依性**: 若比對吻合，代表存在資料相依，立即觸發停頓 (`Stall`) 暫停該指令或管線。
    * **無相依性**: 若無吻合，代表不存在流程相依 (`Flow dependence`)，指令可直接繼續執行。

* **優點 (Advantage)**
  * **避免假相依停頓**: 僅針對真實的流程相依進行檢測，遇到反相依 (`Anti dependence`) 與輸出相依 (`Output dependence`) 時不會誤觸發停頓。

* **缺點 (Disadvantage)**
  * **電路複雜度高**: 比對線路設計比記分板機制 (`Scoreboard`) 更為複雜。
  * **擴充能力受限**: 當管線加深或擴展為多發射超純量架構 (`Superscalar execution`) 時，比對邏輯的硬體複雜度會劇增。

---
### Once You Detect the Dependence in Hardware
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e1e81b40-89e3-4328-9ace-f3e132e1d528" />

* **Key Observation (核心觀察)**
  * **Timing Misalignment**: 兩條指令之間的相依性，會在資料數值真正計算完成並可用 (`Data Value Available`) 之前就被硬體偵測到。

* **Hardware Handling Options (硬體處理選項)**
  * **Option 1 (Immediate Stall)**: 一旦偵測到相依性，立即暫停 (`Stall`) 後續受影響的指令。
  * **Option 2 (Conditional Stall & Forwarding)**: 僅在必要時才停頓，並搭配資料前傳機制 (`Data Forwarding / Bypassing`)，盡可能縮短停頓時間。
  * **Option 3 (Other Advanced Approaches)**: 其他進階處理策略。

---
### Data Forwarding / Bypassing
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0373a4b2-8783-473e-8a07-be2d7fb209fb" />

* **問題與目標 (Problem & Goal)**
  * **傳統瓶頸**: 消費者指令 (`Consumer instruction`) 必須在解碼階段 (`Decode stage`) 停頓等待，直到生產者指令 (`Producer instruction`) 將數值寫回暫存器檔案 (`Register file`)。
  * **優化目標**: 避免管線產生不必要的停頓 (`Unnecessary stalls`)。

* **核心觀察與實作概念 (Observation & Idea)**
  * **關鍵觀察**: 消費者指令所需的資料，可以直接從管線較後的階段 (`Later stage`) 直接供給，不必等待寫回暫存器檔案。
  * **實作機制**: 增加額外的相依性檢查邏輯 (`Dependence check logic`) 與資料前傳匯流排路徑 (`Data forwarding paths / buses`)，只要生產者算出數值，便立即傳送給消費者。

* **機制效益 (Benefit)**
  * **減少停頓**: 消費者指令可以在管線中持續推進，直到資料可被供給的時間點才進行銜接，進而大幅減少管線停頓 (`Less stalling`)。

---
### How to Implement Stalling
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7d690445-b198-43f4-9aa7-19adca3aa2dc" />

* **Stall 核心實作機制**
  * **鎖定管線暫存器**: 凍結 `PC` 與 `IF/ID` 暫存器的更新 (`disable PC and IF/ID latching`)，確保被停頓的指令維持在原本的管線階段[cite: 10]。
  * **注入氣泡 (Bubble Insertion)**: 在被停頓階段的下一個階段注入無效指令或空操作 (`invalid instructions / NOPs`)，此類無效操作被稱為氣泡 (`bubbles`)，藉此維持管線推進與執行的正確性[cite: 10]。

---
### RAW Data Dependence Example & Compile-Time Detection and Elimination

#### 1. RAW Data Dependence Example —— 真實 MIPS 範例
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/796f2c78-c2e9-4720-9b02-c93f3a3b832b" />

用一組實際的 MIPS 指令，驗證「距離多遠才不會讀到錯誤值」的理論：

```
add $s0, $s2, $s3
and $t0, $s0, $s1
or  $t1, $s4, $s0
sub $t2, $s0, $s5
```

* `add` 在 **cycle 5 的前半段** 把結果寫入 `$s0`（`WB` 階段的寫入動作，發生在該 cycle 的前半）
* `and`：在 **cycle 3** 讀取 `$s0`（`ID` 階段）→ 太早了，`add` 根本還沒寫 → **讀到錯誤的值** 
* `or`：在 **cycle 4** 讀取 `$s0` → 一樣太早 → **讀到錯誤的值** 
* `sub`：在 **cycle 5 的後半段** 讀取 `$s0` → 剛好卡在 `add` 寫入（前半）**之後**、自己的 `ID`（後半）**之前** → **讀到正確的值** 

> **關鍵結論**：只要暫存器檔案支援「同一個 cycle 內，前半寫、後半讀」，那麼**距離剛好等於 3 條指令**時，靠這個時序小技巧就能拿到正確值，不需要額外插入 bubble；只有距離 1、2 條的 `and` 和 `or` 才真的需要處理（stall 或 forwarding）。

---

#### 2. Compile-Time Detection and Elimination —— 用「軟體」取代「硬體」插 bubble
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3d3e674c-888d-422b-81a4-313eaa4cb35d" />

前面若用**硬體** stall（`stop upstream` / `drain downstream`）是在執行期間動態插入 bubble；這張投影片介紹另一種思路：**在編譯時期，直接由編譯器把 NOP（空指令）插進指令序列裡**，效果跟硬體 stall 一樣，只是提前在編譯階段就處理好了。

#### 做法

在 `add $s0, $s2, $s3` 和 `and $t0, $s0, $s1` 中間，插入 **2 個 `nop`**：

```
add $s0, $s2, $s3
nop
nop
and $t0, $s0, $s1
or  $t1, $s4, $s0
sub $t2, $s0, $s5
```

* `nop` 在 pipeline 裡老老實實地走完 `IF → ID → ALU → DM → RF` 每個階段，但**什麼實際運算都不做**（純粹佔位用的無效指令）
* 插入 2 個 `nop` 之後，`and` 原本會在 cycle 3 讀 `$s0`，現在被往後推遲到跟 `add` 寫入時間對齊，同樣 `or`、`sub` 也跟著一起順延，全部都能拿到正確的值

#### 核心原則

> **Insert enough independent instructions for the required result to be ready by the time it is needed by a dependent one.**
> 插入「足夠數量、且彼此獨立」的指令，讓相依的來源資料在真正被需要之前就已經準備好。

* 這件事可以在 **compiler（編譯器）層級**完成：由編譯器重新排序（reorder）、重新排程（reschedule），或直接插入 `nop`

#### 跟硬體 Stall 的比較

| 比較項目 | 硬體 Stall | 編譯時期插入 NOP |
|---|---|---|
| 由誰負責偵測與插入 bubble | 硬體（pipeline interlock 邏輯） | 編譯器（在產生機器碼時就排好） |
| 硬體複雜度 | 需要額外的偵測與凍結邏輯 | 硬體不需要做任何事，只要照著執行 |
| 靈活性 | 執行期間動態反應，較保險 | 若編譯器排程不夠聰明，可能塞入不必要的 nop（浪費更多 cycle） |
| 效能代價 | 都是 **CPI 上升**（多花 cycle） | 同左 |

---
### Data Forwarding (Data Bypassing)
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a0db81b1-923b-4814-ab32-e4e40685efd9" />

* **別名與核心概念**
  * **別稱**: 又稱為資料旁路 (`Data Bypassing`)。
  * **即時傳遞**: 一旦計算結果出爐 (`Value is available`)，立即將資料前傳給相依指令 (`Dependent instruction`)。

* **與資料流概念的連結 (Dataflow Principles)**
  * **資料流特性**: 資料一經產生即供給後續指令，且指令會在所有運算元 (`Operands`) 皆就緒時執行。
  * **架構演進**: 資料前傳機制讓傳統管線處理器更貼近資料流執行原則 (`Dataflow execution principles`)。

---
### Data Forwarding（資料旁路）筆記

#### 1. Data Forwarding: Locations in Datapath —— 不用等 WB，直接抄近路
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2d579281-0805-4960-a13c-d9484267a897" />

前面提到的 Stall / 插入 `nop` 都是「傻等」到資料真正寫回暫存器（`WB`）才讓後面指令讀取，但其實資料在更早的階段就已經**算出來、存在硬體的某個暫存位置**了。**Forwarding（旁路）** 的想法就是：直接把這個「已經算好、但還沒正式寫回暫存器」的值，接一條線**直接送給後面需要它的指令**，不用等它走完正式的寫回流程。

用同一組範例指令觀察需要哪些旁路路徑：

```
add $s0, $s2, $s3
and $t0, $s0, $s1
or  $t1, $s4, $s0
sub $t2, $s0, $s5
```

投影片指出三條實際需要的旁路路徑：

1. **From latched output of ALU to input of ALU**
   → `add` 算完的結果會先鎖存在 `ALU/DM` 之間的 pipeline register 裡；`and` 緊接在下一個 cycle 進入 `EX`，剛好可以直接從這個鎖存位置把值接過來當作自己 ALU 的輸入
2. **From WB to input of ALU**
   → 如果指令離 `add` 稍微遠一點（例如 `or`），`add` 的結果這時已經跑到 `WB` 階段（或即將寫回），可以直接從 `WB` 那個節點把值接到 `or` 的 ALU 輸入
3. **From WB to RF (internal in Register File)**
   → 如果指令離得更遠（例如 `sub`），可以讓 `WB` 寫入暫存器檔案的同時，**在暫存器檔案內部**直接把這個值「內部旁路」給正在讀取的指令，等於是同一個 cycle 內「邊寫邊讀」也能拿到正確值

> 白話理解：資料就像接力棒，本來規定一定要跑到終點（`WB`）才能交棒，但 forwarding 讓你可以在**還沒到終點前的任何一個中繼站**，直接把棒子抄近路遞給下一棒，讓下一棒提早開始跑，不用乾等。

---

#### 2. Data Forwarding: Implementation —— 該從哪裡轉、怎麼決定？
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0b1b9092-a691-4fc3-b012-7ab83a3bf128" />

### 旁路的來源只有兩個

* 從 **Memory 階段** 轉過來
* 從 **Writeback 階段** 轉過來
* （都是**轉給 Execute 階段**當作 ALU 的輸入）

#### 什麼時候該觸發旁路？

> **條件**：如果 Memory 或 Writeback 階段的指令，等一下會寫入某個目的暫存器，而這個目的暫存器**剛好等於**目前 Execute 階段指令所需要的來源暫存器 → 就觸發旁路，把值轉送過去

### 如果 Memory 跟 Writeback 兩邊「同時」都符合條件呢？

* **優先讓 Memory 階段的值旁路過去**
* 原因：Memory 階段的指令，是**比 Writeback 階段的指令更晚執行、更新（more recently executed）**的指令
* 換句話說：如果兩邊都有同一個暫存器要寫，代表較舊的那次寫入已經過時了，要用**最新**的那個值才是正確的

---

#### 3. Data Forwarding Is Not Always Possible —— Forwarding 也有失靈的時候
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/881edc78-53ae-4c05-8874-7ff197e7ffd9" />

#### 問題範例

```
lw  $s0, 40($0)
and $t0, $s0, $s1
or  $t1, $s4, $s0
sub $t2, $s0, $s5
```

* `lw`（load word）要讀記憶體，它的資料**必須等到 `Memory` 階段結束才真正拿到**（不像 `add` 那樣在 `EX` 階段就算完）
* 緊接在後面的 `and`，在下一個 cycle 就進入自己的 `EX` 階段，**需要 `$s0` 的值時，`lw` 連 `Memory` 階段都還沒跑完**——圖上標記為 `Trouble!`
* 也就是說：**`lw` 的結果沒辦法即時旁路給緊接在後面那條指令的 `Execute` 階段**

#### 為什麼不能硬幹「乾脆從 Memory 階段拉一條更早的線」解決？

* 理論上或許可以想辦法把時序卡更緊，但這樣做等於是要求 **`lw` 的資料存取速度要更快、或提前完成**
* 這會拉長 datapath 中某個環節的組合邏輯路徑，**破壞「Critical Path Design」這個核心設計原則**（還記得之前筆記提過的三大設計原則嗎？）
* 所以現實中的做法是：**只能容忍這一種特定情況（load 之後緊接著用該值的指令）沒辦法完全靠 forwarding 解決**，仍然需要搭配至少 1 個 cycle 的 stall（這種特定情況通常稱為 *load-use hazard*）

#### 這張投影片的重點結論

*  **Forwarding 通常足以解決大部分的 RAW 資料相依**（不需要每次都 stall）
*  但**並非萬能**：受限於「pipeline 設計」與「不同指令本身的延遲特性」（例如 `lw` 天生比 `add` 晚才能拿到資料），有些情況下 forwarding 就是做不到，只能靠 stall 補救

---
### Hardware Needed for Stalling
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f11eeed6-9966-417e-985b-9a8076f1a84f" />

* **硬體支援機制 (Hardware Support for Stalling)**
  * **致能控制 (`EN`)**: 在 `Fetch` 與 `Decode` 階段的管線暫存器加入致能輸入腳位 (`enable inputs / EN`)。
  * **同步清除控制 (`CLR`)**: 在 `Execute` 階段的管線暫存器加入同步重設腳位 (`synchronous reset/clear / CLR`)。
  * **無效標示位元 (`INV Bit`)**: 或為每個管線暫存器關聯一個無效位元 (`INV bit`)，用以標示暫存器內容為無效 (`INValid`) 狀態。

* **`lw` 停頓處理流程 (Handling `lw` Stall)**
  * **鎖定前段管線暫存器**: 維持 `Decode` 與 `Fetch` 階段管線暫存器的數值不變，同時啟動控制訊號 `StallID` 與 `StallF`。
  * **清空執行階段並注入氣泡**: 清除 `Execute` 階段暫存器的內容以產生氣泡 (`bubble`)，同時啟動控制訊號 `FlushE`。

---
### Control Dependence
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/156eebb0-d41a-440a-aec9-740281b84b7d" />

* **核心概念與問題 (Core Concept & Question)**
  * **取指位址判定**: 下一個週期的取指位址 (`Fetch PC`) 應為下一條指令的記憶體位址。
  * **隱含控制相依**: 理論上，所有指令在執行順序上皆控制相依 (`Control dependent`) 於前一條指令。

* **非控制流指令處理 (Non-Control-Flow Instructions)**
  * **順序執行位址**: 若擷取到的指令為非控制流指令 (`Non-control-flow instruction`)，下一個 `Fetch PC` 即為順序中的下一條指令位址 (`Next-sequential instruction`)。
  * **判定條件**: 只要已知該指令的長度大小 (`Instruction size`)，即可輕鬆計算並決定下一個位址。

* **控制流指令挑戰 (Control-Flow Instructions)**
  * **下個 PC 決定難題**: 若擷取的指令為控制流指令 (`Control-flow instruction`)，該如何提前精確決定下一個 `Fetch PC`？
  * **指令型態識別**: 在僅進行取指階段時，硬體該如何即時識別該指令是否屬於控制流指令？

---
### Branch Prediction
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7b30e31d-389c-4553-8090-d3f355c491aa" />

* **核心概念 (Core Concept)**
  * **PC 相依性**: 分支預測本質上是資料相依性的一種特例，即對程式計數器 (`dependence on PC`) 的相依。

* **`beq` 分支指令處理 (Handling `beq` Instructions)**
  * **延遲解析**: 條件分支指令 (`Conditional branch`) 直到管線的第四階段才能解析出結果 (`Resolved`)。
  * **提前取指**: 在分支結果解析出來前，後續的指令就已經被擷取入管線中。
  * **簡單預測範例 (`Always Not Taken`)**:
    * 永遠預測擷取下一條順序指令 (`Next sequential instruction`)。
    * 此策略稱為「永遠不發生」預測 (`Always not taken prediction`)。
    * 若最終分支成功發生 (`Taken`)，則需清除 / 無效化 (`Flush / Invalidate`) 錯誤擷取的指令。

* **分支預測錯誤懲罰 (Branch Misprediction Penalty)**
  * **懲罰定義**: 當分支預測錯誤時，必須從管線中清除 (`Flushed`) 的指令數量。
  * **優化策略**: 可透過提早解析分支結果來降低懲罰，此方法稱為「早期分支解析」(`Early branch resolution`)。

---

[回目錄](#toc)

---
<a id="m09d23"></a>

## 2026 年 9 月 23 日

## 今日進度：
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L13](https://www.youtube.com/watch?v=ECp41bY0SMg&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=16)


## 關鍵知識/詞彙：

### Multi-Cycle Execute：不同指令的執行時間本來就不一樣
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d4217be6-1b86-4ca6-bec1-ca3e00d4a783" />

* 不是所有指令在 `EXECUTE` 階段都花一樣的時間
* 想法：讓不同的 functional unit（如 Integer add、Integer mul、FP mul、Load/store）各自有不同的執行週期數，且可以是 pipelined 或 non-pipelined
* 好處：可以讓後面沒有相依關係的指令，提早在其他 functional unit 開始執行，不用等前面那條長延遲的指令做完

#### 問題來了：順序被打亂
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7e2489a7-e73c-4deb-b99c-9a65cba222f0" />

用一個例子說明：

```
DIV R4 <- R1, R2      (執行需要很多 cycle)
ADD R3 <- R1, R2      (執行只需要 1 個 cycle)
```

* `DIV` 因為需要很多 cycle 才能完成 `EXECUTE`，所以它的 `WRITEBACK` 反而比後面很快執行完的 `ADD` 還要晚
* 結果：**指令的完成順序（completion order）跟程式原本的順序（program order）不一致**
* 這違反了 von Neumann 架構「循序語意（sequential semantics）」的基本假設
* 更嚴重的問題：**如果 `DIV` 執行到一半發生例外（例如除以零）呢？** 這時候後面的 `ADD` 可能都已經寫回結果了，但程式邏輯上 `DIV` 明明排在 `ADD` 前面

---

### 用電車比喻理解 Exception

投影片用蘇黎世街頭電車的一系列照片做比喻：

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/05451e95-d309-400f-984d-6cd6429fa572" />


* 紅框標記的電車代表「觸發例外的那條指令」，因故（類比：號誌、行人、車流）延遲了

* 黃框標記的是「因為例外而被延遲的後續指令」——即使它本來動作更快，也必須等前面那個「觸發例外的指令」先被處理完，才能繼續往前

* 最後電車重新排好順序繼續往前開，代表「例外被處理並解決」（Exception Handled & Resolved）

核心概念：**即使硬體實際上是亂序（out-of-order）完成工作，最終呈現給外界（程式）的順序，必須看起來像是照著原本規劃好的順序在走。**

---

### Exceptions 與 Interrupts 的定義
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/85e0024d-49b4-4668-8879-5b4b8548fe6d" />

* **Exception（例外）**：因為程式執行內部的問題而產生的「未預期」變化或中斷
* **Interrupt（中斷）**：因為外部事件，需要處理器處理而產生的「未預期」變化或中斷

兩者都需要：

1. 停止目前的程式
2. 儲存 architectural state（架構可見狀態）
3. 處理該 exception/interrupt，切換到對應的 handler
4. （若情況允許）處理完後返回原本的程式繼續執行

#### 常見範例
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e28a9e2b-5f3b-4d22-ae66-b0a95867bf67" />


| 類型 | 範例 |
|---|---|
| Exception | Divide by zero、Overflow、Undefined opcode、General protection（存取保護違規）、Page fault |
| Interrupt | I/O 裝置需要服務（鍵盤、視訊輸入）、系統計時器到期、電源異常、Machine check |

#### Exceptions 與 Interrupts 的差異
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ec28bfed-3cc9-4c5b-ad40-eccec2a1bbe5" />


| 比較項目 | Exception | Interrupt |
|---|---|---|
| 成因 | 來自目前執行中的 thread 內部 | 來自 thread 外部 |
| 何時處理 | 被偵測到（且確認不是投機執行）的當下就處理 | 找方便的時機處理（除非是高優先權，如電源異常、machine check） |
| 優先權 | 依 process 而定 | 視情況而定 |
| 處理情境（context） | process 層級 | system 層級 |

#### Aside：x86-64 ISA Manual 的說法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c87c59c3-2324-44eb-b1aa-7e09cfc77c5d" />


Intel 官方手冊描述：中斷或例外發生時，目前執行中的程序會被暫停，處理器改去執行對應的 handler；handler 執行完畢後，處理器會恢復被中斷的程序繼續執行，且這個恢復過程對程式而言應該是「連續、沒有中斷痕跡」的，除非例外已經無法恢復、或中斷直接終止了程式。

---

### 什麼是 Precise Exception（精確例外）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0fa8b64a-37cc-4be1-ae3d-366928309c3d" />


**定義**：當一個 exception 或 interrupt 準備要被處理時，architectural state 應該保持「一致（consistent / precise）」，具體滿足兩個條件：

1. 所有排在它**前面**的指令，都必須已經完全 retire（完整跑完並更新 architectural state）
2. 沒有任何排在它**後面**的指令被 retire

> **Retire = Commit**：意思是「完成執行，並把結果正式寫入 architectural state」

這樣才能保持「循序指令之間有一條乾淨、清楚的分界線」。

---

### Pipeline 中如何偵測與處理 Exception
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ba204208-c837-4d50-b58a-5ffcc8cc2386" />

當 pipeline 裡「最舊、準備要 retire」的那條指令被偵測到發生 exception 時，control logic 要做以下事情：

1. 確保 architectural state 是精確的（register file、PC、memory 都對齊到正確狀態）
2. Flush（清空）pipeline 中所有比它更年輕（更晚進來）的指令
3. 依照 ISA 規定，儲存 PC 與相關暫存器內容
4. 把 fetch engine 重新導向到對應的 exception handling routine

---

### 為什麼我們需要 Precise Exception？
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/33e72ee3-d197-4d2f-9277-d169fa9e866b" />


* von Neumann 模型的 ISA 語意本來就是這樣規定的（對比 dataflow 模型）
* 有助於軟體除錯（debugging）
* 讓 exception 之後可以（相對容易地）恢復（recovery）
* 讓 process 可以被重新啟動（restartable processes）
* 支援軟體層級的 trap（例如用軟體實作某些 opcode）

---

### 確保 Precise Exception 的做法：Single-cycle 與 Multi-cycle 架構
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/58e5bc33-930e-4f7a-95c6-212c040983b2" />


#### Single-cycle：天生就很簡單

* 「指令的邊界」剛好等於「clock cycle 的邊界」
* 一條指令保證在 1 個 cycle 內完成，不可能出現違反循序語意的情況

#### Multi-cycle：在 FSM 裡加特殊狀態

* 在控制 FSM 裡額外加入「導向 exception/interrupt handler」的特殊狀態
* 只在「精確的狀態點」（也就是在 fetch 下一條指令**之前**）才切換去 handler，藉此保證乾淨的分界

#### 具體實作範例（LC-3/MIPS 風格的 multi-cycle datapath）

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4ce4c9ec-e887-415d-8698-0ab99bddc574" />


* **EPC register（Exception PC）**：存放「觸發例外的那條指令」的 PC
* **Cause register**：存放例外發生的原因
* **Exception Handler** 統一從固定位址 `0x80000180` 開始執行

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/99a4b2b5-ed5f-4b7a-b22e-f6539b0a3699" />


* 支援的例外類型：`Overflow`（溢位）與 `Undefined instruction`（未定義指令）
* 特殊指令 `mfc0`：用來把 Cause register 裡記錄的例外原因，複製到一個一般用途的暫存器裡，讓軟體 handler 可以進一步判斷該怎麼處理

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a575af3f-c143-4909-8be9-301236e713ee" />


* FSM 裡新增的狀態：`S12（Undefined）`、`S13（Overflow，在 ALU Writeback 途中偵測到溢位就跳過去）`、`S14（MFC0）`
* Handler 的完整流程：跳到 handler → 把暫存器存到 stack → 用 `mfc0` 讀 cause 決定怎麼處理 → 處理完後把暫存器從 stack 還原 → 用 `mfc0` 把 `EPC` 複製到 `$k0` → 用 `jr $k0` 跳回去繼續執行

---

### Pipeline 架構下的複雜化：Multi-Cycle Execute 讓問題更嚴重
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/aacffd5d-5c7b-4f73-8ef9-b904e2e580be" />


跟第 2 節一樣的 `DIV` / `ADD` 例子，但這次放在真正的 pipeline 情境下看：

* 因為不同 functional unit 執行時間不同，指令的 `WRITEBACK`（也就是 retire）順序會亂掉
* 如果 `DIV` 中途發生例外，但排在它後面、原本應該晚一點才 retire 的 `ADD` 卻已經先 retire 完了 —— 這就直接違反 Precise Exception 的兩個條件

---

### 一個直覺但代價很高的解法：讓所有指令都花一樣的時間
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3705166e-84a6-4ece-9f4c-b2c548162faf" />


* **想法**：不管是哪種指令，統一都用「最慢那個 functional unit」所需要的 cycle 數
* **缺點**：
  * 最壞情況的指令延遲，會決定所有指令的延遲（回到 single-cycle 架構同樣的老問題）
  * 記憶體操作（load/store）延遲通常變化很大，也很難簡單套用這個做法
* 結論：這個做法太浪費效能，需要更聰明的解法

---

### 真正的解法方向：允許亂序完成，但要能「假裝」還是循序的
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7cf5937e-1338-4dc1-9680-3e486efe2d30" />

**核心問題**：當指令可以不照程式順序完成（out-of-order completion）時，要怎麼確保 exception 仍然是 precise 的？

課程提到四種解法，但**只詳細講解第一種（Reorder Buffer）**，其餘三種明確說明「這堂課不會涵蓋細節」，有興趣可以自己看補充投影片和影片：

1. **Reorder Buffer（ROB）** —— 本堂課重點
2. History Buffer（不深入講）
3. Future Register File（不深入講）
4. Checkpointing（不深入講）

> 參考文獻：Smith and Plezskun, *Implementing Precise Interrupts in Pipelined Processors*, IEEE Trans on Computers 1988 / ISCA 1985。

---

### Reorder Buffer（ROB）詳解

#### 核心想法

**讓指令可以亂序完成（out-of-order），但在真正把結果寫回 architectural state 之前，先重新排回程式順序（reorder）。**

#### 運作流程
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6e30a717-f5e1-4b25-924f-07f54d31bb27" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4302646d-62cf-424c-a731-6ac53bf22681" />


* 指令在 **Decode** 階段時，會在 ROB 裡預先保留「下一個循序位置」的一個 entry（依照程式順序分配）
* 指令執行完成時，把運算結果先寫進**自己的 ROB entry**（而不是直接寫進 register file）
* 只有當一條指令**是 ROB 裡最舊的（oldest）**、而且**沒有發生 exception**，它的結果才會被搬到真正的 register file 或 memory 裡（也就是正式 retire）

> ROB 在硬體上是用**環狀佇列（circular queue）**實作的

#### ROB Entry 裡面有什麼
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a2465d8b-111f-4d60-848d-6ec5d40ccfc6" />

一個 ROB entry 需要包含：

* Valid 位元（這個 entry 是否有效）
* 目的暫存器 ID（Dest reg ID）
* 目的暫存器的值（Dest reg value）
* 是否已經寫入結果（Dest reg written?）
* 若是 store 指令：Store 位址、Store 資料
* 該指令的 PC
* 額外的 valid bits，用來追蹤結果是否已經準備好、指令是否已經執行完成
* 是否發生 exception 的標記

#### 為什麼需要這些欄位

要能做到三件事：

1. 正確地把亂序完成的指令，重新排回程式順序
2. 若指令可以順利 retire，把結果正式更新到 architectural state
3. 若在 retire 之前偵測到 exception/interrupt，能夠精確地處理

#### 如果後面的指令需要用到「還在 ROB 裡、還沒正式寫回」的值怎麼辦？

* **做法一（差）**：直接 stall，等到值真正寫回 register file 才讓後面指令繼續 —— 等於讓整個 pipeline 停下來
* **做法二（好）**：直接從 ROB 裡把值讀出來，不用等它真正寫回 register file

#### Reorder Buffer 怎麼被存取
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9c06a7d7-1767-4ad0-92a7-26bfa0a6e476" />


一個暫存器的值，實際上可能存在於三個地方之一：

1. Register File（已經正式寫回）
2. Reorder Buffer（已經算完，但還沒正式 retire）
3. Bypass / forwarding path（剛算出來，正在轉送的路上）

存取方式的差異：

* **Register File**：是一般的 RAM，用 Register ID 當作「位址（address）」直接索引存取
* **Reorder Buffer**：是 CAM（Content Addressable Memory，內容定址記憶體），要用 Register ID 去「搜尋」內容裡符合的那個 entry

#### 簡化 ROB 存取：用間接指標（Indirection）取代真正的內容搜尋
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/578fd96d-cb21-41bf-a3d3-66be8022a739" />


* 想法：**先查 Register File**，檢查該暫存器是否「valid（有效，已經是最新值）」
* 如果不是 valid，代表這個暫存器目前有一條「還在執行中的指令」要寫入它——這時 Register File 裡存的不是資料本身，而是**指向 ROB 對應 entry 的一個 tag / 指標**
* 拿到這個 tag 之後，再去 ROB 查對應 entry，取得真正的值
* 好處：**ROB 本身就不再需要做內容搜尋（CAM），變成單純用 tag（位址）索引即可**
---

#### **情境**：想像 Register File 就是一整排寫著名字的**置物櫃**（`R0`、`R1`、`R2`...）。你想要拿 `R3` 的東西，走過去開櫃子看，理論上應該要直接看到東西——但問題是，這個東西可能**還在生產線上、還沒做好放進去**。

#### **沒有這個優化之前的做法（笨方法）**：

- 如果 `R3` 的東西還沒做好，你就跑去 ROB 那一長排「半成品暫存區」，一個一個櫃子翻找：「有沒有哪個半成品，標籤寫的是要給 `R3` 的？」
- 這就是所謂的 **CAM（內容搜尋）**——你不知道東西在哪一格，只能「用內容去找格子」，很沒效率（想像你要在一整排沒有編號的箱子裡，靠翻找裡面的紙條才知道是哪一箱）

#### **加上間接指標之後的做法（聰明方法）**：

- 你走到 `R3` 的置物櫃前，先看櫃子上有沒有貼一張**「認領單」**
- 如果沒貼紙條 → 代表東西已經在櫃子裡了，直接拿走，結束
- 如果貼了一張紙條，上面寫著「請到 ROB 的第 14 號箱去拿」→ 你就直接走到**第 14 號箱**（不用翻找，因為紙條已經明確告訴你箱號了），把東西拿出來

---

#### **對照回技術名詞：**

| 比喻 | 技術名詞 |
|---|---|
| 置物櫃上的「認領單」 | Register File 裡存的 **tag**（指向 ROB entry 的指標） |
| 「請到第 14 號箱」 | ROB 裡對應的那個 **entry 編號** |
| 翻找一整排沒編號的箱子 | ROB 原本要用 **CAM（內容搜尋）** 才找得到值 |
| 直接走到第 14 號箱拿 | 現在 ROB 可以直接**用編號當地址索引**，變成普通的 RAM 存取 |

#### **一句話總結**：以前是「拿著東西的內容去 ROB 裡大海撈針」，現在是「Register File 先幫你把『去哪一格拿』這件事寫好紙條貼著，你直接照著紙條走過去拿」——查詢方式從「靠內容找」變成「靠地址找」，自然快很多、硬體也簡單很多。
--


#### 真實案例：Intel Pentium III / Pro 的 ROB
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3c6efca1-a9ed-46f4-88d0-99ca88c5eab6" />


* Pentium III/Pro 用一個叫 **RAT（Register Alias Table，暫存器別名表）** 的結構
* RAT 指向每個架構暫存器「目前的值究竟放在哪裡」（可能在 ROB，也可能已經退休到 RRF——Retirement Register File）

#### 重要觀念：用 ROB 做暫存器重新命名（Register Renaming）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7c93e2e4-1327-486f-9a2a-34c000392002" />



* **Output dependence（WAW）** 與 **Anti dependence（WAR）** 其實不是真正的資料相依（true dependence），它們只是因為 ISA 裡「暫存器編號有限」，導致不同、彼此無關的運算結果被迫共用同一個暫存器名稱
* 解法：把「暫存器 ID」重新命名（rename）成「這次要寫入它的那個 ROB entry ID」
  * 邏輯上：`Architectural register ID → Physical register ID`（也就是 ROB entry）
  * 重新命名之後，後續指令是透過 ROB entry ID 來取值，而不是直接綁死那個暫存器編號
* 效果：**消除了 anti 跟 output dependence**，讓機器感覺上好像擁有遠比實際架構暫存器數量更多的暫存器可用

（複習：三種資料相依類型——`Flow dependence / RAW`、`Anti dependence / WAR`、`Output dependence / WAW`）
---
### Register Renaming 為什麼能消除 Anti / Output Dependence

#### 核心觀念

* **Output dependence（WAW）** 與 **Anti dependence（WAR）** 都不是真正的資料相依（true dependence）
* 它們會發生，純粹是因為 **ISA 裡的暫存器編號數量有限**，導致不同、彼此完全無關的運算結果，被迫共用同一個暫存器名稱（例如都叫 `R3`）
* 解法：把「暫存器 ID」重新命名（rename）成「這次要寫入它的那個 ROB entry ID」
  * 邏輯上：`Architectural register ID → Physical register ID`（也就是 ROB entry）
  * 重新命名之後，後續指令是透過 ROB entry ID 來取值，而不是直接綁死那個暫存器編號
* 效果：**消除了 anti 跟 output dependence**，讓機器感覺上好像擁有遠比實際架構暫存器數量更多的暫存器可用

> 複習：三種資料相依類型——`Flow dependence / RAW`、`Anti dependence / WAR`、`Output dependence / WAW`

#### 白話解釋：用「飯店房號」比喻

**關鍵重點先講清楚**：差別不在於「要不要指定寫入位址」（本來就一定會指定要寫到哪裡），而在於——**同一個暫存器名字（如 `R3`）被重複使用時，以前大家會搶用「同一個固定位置」，重新命名之後，每一次寫入都會拿到「屬於自己的、全新的位置」，不用跟別人共用。**

#### 沒有重新命名之前

假設飯店只有 32 間房（32 個架構暫存器），房號是固定的。今天不同的旅客（不同時間點的指令）都被分配到「303 號房」（因為 ISA 只有這麼多房號可以用），即使他們彼此完全不認識、互不相干：

* 旅客 A 進 303 號房入住（第一個要寫 `R3` 的指令）
* 旅客 B 也被分配到 303 號房（後面某個也要寫 `R3` 的指令，跟 A 毫無關係，只是剛好也用到 `R3` 這個名字）
* 問題：**B 必須等 A 退房、房間打掃完，才能真正入住**——即使 B 跟 A 做的事完全無關，也被迫排隊等同一個房間
* 這就是 anti / output dependence：是「名字」造成的假相依，不是真正的資料相依

#### 重新命名之後

* 飯店後面其實還有一大堆「臨時房間」（ROB entries）沒被算進正式的 32 間房裡
* 每次有人要辦理入住，飯店櫃檯（renaming 邏輯）都會說：「你不要真的住進 303 號房，我先安排你去臨時房間 87 號，等你退房手續都辦好、輪到你了，我才把你的行李正式搬進 303 號房」
* 這樣一來，旅客 A 去臨時房 87 號，旅客 B 去臨時房 92 號——**兩人可以同時入住、同時辦事，完全不用互相等待**
* 只有到最後「正式搬進 303 號房（retire）」這一步，才需要照順序來（這也是為什麼 retire 一定要 in-order）

---

#### 一句話總結

* **重新命名前**：不同指令只要目的暫存器名字一樣（都叫 `R3`），就會被綁定到「同一個實體位置」，彼此卡住
* **重新命名後**：每個指令的這一次寫入，都會拿到「屬於它自己、獨一無二」的實體位置（ROB entry），跟其他同名的寫入完全分開，互不干擾

「機器感覺上有更多暫存器可以用」的真正原因是：**實際能同時存在的「儲存位置」數量，從「架構規定的 32 個」暴增到「ROB 裡有幾個 entry 就有幾個」**——因為每次寫入都不再共用固定的 32 個位置，而是各自佔一個臨時位置，自然就不會互相卡到了。

---


#### 帶有 ROB 的 In-Order Pipeline 各階段定義
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/dd397c07-e7aa-493f-b22e-f0c9de020072" />


* **Decode（D）**：存取 register file / ROB，在 ROB 裡分配一個 entry，檢查指令是否可以開始執行，若可以就 dispatch 出去
* **Execute（E）**：指令可以**不按照順序完成**（out-of-order）
* **Completion（R）**：把結果寫進 ROB（尚未正式生效）
* **Retirement / Commit（W）**：檢查目前最舊的指令是否有 exception；如果沒有，就把結果正式寫進 architectural register file 或 memory；如果有，就 flush 整條 pipeline，並跳到 exception handler

> 整體特性：**Dispatch/Execution 是 out-of-order，但 Retirement 一定是 in-order。**

#### Reorder Buffer 的優缺點
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/765144bd-5936-47d1-b5bc-8d161c074c7a" />


**優點**

* 概念上對於支援 precise exception 相對單純直覺
* 可以消除 false dependence（也就是前面提到的 anti / output dependence）

**缺點**

* 需要額外存取 ROB，才能拿到那些「還沒正式寫回 register file」的結果
* 不管是用 CAM（內容搜尋）還是用 indirection（間接指標），都會增加額外的延遲（latency）與硬體複雜度

---

### 總結

* Pipeline 讓不同延遲的指令有機會亂序完成，但這會破壞 von Neumann 架構原本「循序執行」的語意保證
* **Precise Exception** 就是要確保：不管硬體內部怎麼亂序執行，對外呈現出來的狀態永遠像是「乾淨地照著程式順序，一條一條做完」
* Single-cycle 跟 Multi-cycle 架構天生比較容易做到這件事；但在追求高效能的 pipeline（甚至未來會學到的 Out-of-Order Execution）架構下，就需要額外的硬體機制
* 本堂課詳細講解的解法是 **Reorder Buffer（ROB）**：讓指令亂序完成、但強制依照程式順序 retire，並透過 register renaming 順便解決了 anti / output dependence 的問題
* 其餘三種解法（History Buffer、Future Register File、Checkpointing）是進階閱讀教材，明天的課程會接著進入 **Out-of-Order Execution**，這些機制屆時可能會再被提到。

---

[回目錄](#toc)

---
<a id="m09d30"></a>

## 2026 年 9 月 30 日

## 今日進度：

### 資料：複習7/3 - 9/23 內容


[回目錄](#toc)

---
<a id="m10d04"></a>

## 2026 年 10 月 4 日

## 今日進度：

### 刷題：複習 HDLBits 7/3 - 9/30 進度


[回目錄](#toc)

---
<a id="m10d05"></a>

## 2026 年 10 月 5 日

## 今日進度：
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L14](https://www.youtube.com/watch?v=d7PWsgQs7rI&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=17)


## 關鍵知識/詞彙：

### 問題所在：In-order Dispatch 還是會卡住
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/028702d8-7922-4b42-99c6-0e76d87c9595" />


即使已經有 ROB 消除了假性相依，**in-order pipeline 仍然要求指令必須按照程式順序被送進 functional unit（這個動作稱為 dispatch）**。

#### 範例：一條「還沒準備好」的指令會卡住整條 pipeline
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/04ab4025-159a-47ef-821a-274fae768f7f" />


課程用一個類似上次 exception 的「街景連續照片」比喻：一條長延遲指令卡在 pipeline 前面動不了，即使後面緊接著一條完全獨立、本來可以馬上執行的指令，也因為 in-order dispatch 的規定，**被迫跟著一起卡住，無法提早進入它自己的 functional unit**。直到前面那條長延遲指令終於處理完，後面獨立的指令才終於能夠被 dispatch 執行。

#### 用程式碼具體看這個問題
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4a024579-b8bc-4cd7-8dd1-47fa6499d2ff" />


```
MUL R3, R1, R2        LD  R3, R1(0)
ADD R3, R3, R1         ADD R3, R3, R1
ADD R4, R6, R7         ADD R4, R6, R7
MUL R5, R6, R8         MUL R5, R6, R8
ADD R7, R9, R9         ADD R7, R9, R9
```

* 兩段程式碼的共通點：**第一條 `ADD` 會卡住整條 pipeline**，因為它需要的來源暫存器還沒 ready，導致它後面本來彼此獨立的指令全部無法被 dispatch
* 兩段程式碼的差異：右邊是 `LD`（load），**它的延遲是執行期間才知道的（variable latency，例如 cache miss 與否）**，編譯器在編譯時期根本無法預先得知，所以沒辦法單靠編譯器重新排程來解決

---

### 解法方向：Out-of-order Dispatch
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ccf7fff0-9ffd-4d8b-8408-5eebda492c87" />


* **問題**：in-order dispatch（排程/執行）
* **解法**：out-of-order dispatch（排程/執行）
* 其實這個想法源自 **Dataflow（資料流）模型**：只要一條指令的輸入都準備好了，就可以「開火（fire）」執行它，不需要管它在程式裡原本排在哪裡；只是這裡不會把這個概念直接暴露在 ISA 層級，而是用硬體動態達成

#### 順便一提：還有哪些方法可以避免 dispatch stall？

1. 編譯時期的指令排程/重排（Compile-time instruction scheduling）
2. Value prediction（值預測）
3. Fine-grained multithreading（細粒度多執行緒切換）

---

### Out-of-order Execution（Dynamic Scheduling）核心想法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8f2a3d1c-b7b2-48be-97b8-0c032f5eba23" />


* **想法**：把「還沒準備好」的指令，移到旁邊的「休息區」，不要擋住後面獨立的指令
  * 這個休息區就叫做 **Reservation Station（保留站）**
* 在保留站裡，持續監看每條指令所需要的來源「值」是否已經備齊
* 當一條指令的所有來源值都準備好了，就「開火（fire）」把它 dispatch 出去
  * **指令是依照 dataflow（資料流）順序被 dispatch，而不是依照 control-flow（控制流／程式）順序**
* **好處**：**Latency tolerance（延遲容忍度）**——即使某條指令延遲很長，其他獨立指令依然可以提早執行並完成

#### In-order 與 Out-of-order Dispatch 的比較（同一段程式）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b64623e8-86dd-48de-a6f1-7cd083cffcc4" />


課程用一組含 `IMUL`、`ADD` 的範例比較兩種 dispatch 方式所需要的總 cycle 數：

* **In-order dispatch + precise exceptions**：需要 **16 cycles**
* **Out-of-order dispatch + precise exceptions**：只需要 **12 cycles**

> 關鍵差異：in-order 版本中，一旦某條指令要「STALL」等待來源值，後面所有指令都要跟著卡住；out-of-order 版本中，指令只是在保留站裡「WAIT」，不會擋住其他已經 ready 的指令先執行。

---

### 要實現 Out-of-Order Execution，硬體需要做到四件事
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f1cf3d07-f858-4c13-9c0f-05d457dc22e2" />


#### 1. **把「消費者」跟「生產者」串連起來**
   * 做法：Register Renaming——幫每個資料值綁上一個獨一無二的「tag（標籤）」
     
#### 2. **把指令緩衝起來，直到它真正準備好執行**
   * 做法：Renaming 完成之後，把指令放進 Reservation Station
     
#### 3. **讓每條指令自己追蹤來源值是否已經備齊**
   * 做法：當某個值真正被算出來時，把它的 tag 廣播出去（broadcast）；每條在等待中的指令會拿自己記住的 source tag 跟廣播出來的 tag 比對，比對成功就代表這個來源值變成 ready 了
     
#### 4. **當一條指令所有來源值都 ready 時，把它 dispatch 到對應的 functional unit**
   * 這條指令會「甦醒（wake up）」；如果同時有多條指令都甦醒、但功能單元只有一個，就需要「select（選擇）」機制挑一條先執行

---

### Tomasulo's Algorithm
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e585ce87-b4e5-469d-a7ec-e52eb6e59120" />


* 這套支援暫存器重新命名的 Out-of-Order 演算法，由 **Robert Tomasulo** 發明，原本用在 **IBM 360/91** 的浮點運算單元（FPU）上
  * 參考文獻：Tomasulo, *An Efficient Algorithm for Exploiting Multiple Arithmetic Units*, IBM Journal of R&D, 1967
* **跟原始版本最大的差異**：現代處理器還額外要求支援 **Precise Exceptions**（原始 Tomasulo's Algorithm 本身並沒有考慮這件事）
  * 這部分的延伸由 HPS（Patt, Hwu, Shebanow 等人）在 1985 年提出
* 目前絕大多數高效能處理器都採用 Out-of-Order 的變形，例如：Intel Pentium Pro、AMD K5、Alpha 21264、MIPS R10000、IBM POWER5、IBM z196、Oracle UltraSPARC T4、ARM Cortex A15、Apple M1 等

#### Two Humps in a Modern Pipeline（現代 pipeline 的兩個隆起）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5cc4b386-a8b6-4896-bdfa-5bc325eae322" />


現代的 OoO pipeline 可以想像成有兩個「駝峰」：

#### 1. **Hump 1：Reservation Stations（scheduling window，排程窗口）**
   
#### 2. **Hump 2：Reordering（reorder buffer，也叫 instruction window 或 active window）**

整體流程是：`Fetch → Decode（in order）→ 進入保留站等待、無序執行（out of order）→ 透過 ROB 排回程式順序、依序 Retire（in order）`

#### 通用 OoO Processor 架構 
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/353c2dab-7208-4ca4-965e-e08280e4a775" />


#### IBM 360/91 的 Tomasulo 機器架構（歷史範例）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/873db4f7-12f3-4b6b-9650-8a73b28f8c41" />


主要組成：

* **Load buffers**：從記憶體載入資料
* **Store buffers**：準備寫回記憶體
* **FP Registers**：浮點暫存器
* **Reservation Stations**：連接到各個 FP Functional Unit
* **Common Data Bus（CDB）**：負責把運算結果的 tag 跟 value 廣播出去，讓所有在等待的保留站都能同時接收

---

### Register Alias Table（RAT）：重新命名的具體實作
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3e830dec-84ad-4165-b853-1fda50f55499" />


RAT（Register Rename Table）的每一個 entry 包含：

| 欄位 | 意義 |
|---|---|
| Valid | 若為 1，代表這個暫存器目前的 `Value` 欄位就是正確的值，可以直接使用 |
| Value | 暫存器目前的實際值（只有 Valid=1 時才有意義） |
| Tag | 若 Valid=0，這裡存的是「將會產生這個值」的保留站（或 ROB）entry 編號，之後要靠這個 tag 去找到正確的值 |

> **一句話**：Valid 為真就直接讀 Value；Valid 為假就記住 Tag，等那個 Tag 被廣播出來時再去抓 Value。

---

### Tomasulo's Algorithm 的詳細執行流程
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d26da6d1-89dc-4aec-84be-6f229937c82d" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/121e4bf3-515c-4189-9769-ca0fce4bd7c1" />


#### 1. **若有空的保留站可用才能 rename**：把指令連同重新命名過的來源運算元（值或 tag）一起放進保留站；若沒有空的保留站，就 stall

#### 2. **在保留站裡等待期間**，每條指令：
   * 持續監看 Common Data Bus（CDB）上廣播的 tag，看是否跟自己記住的來源 tag 相符
   * 一旦看到相符的 tag，就把對應的 value 抓下來存進保留站
   * 當兩個來源運算元都備齊了，這條指令就「準備好可以被 dispatch」
     
#### 3. **一旦準備好，就把指令 dispatch 給對應的 Functional Unit 執行**

#### 4. **指令在 Functional Unit 執行完畢後**：
   * 搶 CDB 的使用權（arbitrate for CDB）
   * 把「tag + value」廣播到 CDB 上
   * Register File 也連接在 CDB 上：如果 register file 裡記錄的 tag 跟廣播出來的 tag 相符，就把這個廣播值寫進對應的暫存器（並把 valid bit 設為真）
   * 回收這個 rename tag（因為系統裡已經不再需要用這個 tag 去指向任何東西了）

---

### 練習範例：計算不同架構下所需的 cycle 數
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/63af605a-71e4-4382-af36-61fb72b8734b" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/11ade338-2ecc-41bd-914d-9550cbd32503" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/77b70420-3d6f-47fb-9d63-5433f969e90e" />


```
MUL R3, R1, R2
ADD R5, R3, R4
ADD R7, R2, R6
ADD R10, R8, R9
MUL R11, R7, R10
ADD R5, R5, R11
```

假設：`ADD` 執行需要 4 個 cycle，`MUL` 執行需要 6 個 cycle；只有一個加法器、一個乘法器。

| 架構 | 所需 cycle 數 |
|---|---|
| 完全不管線化（non-pipelined） | 50 cycles（`4×7 + 2×11`） |
| In-order-dispatch pipeline，**沒有** forwarding | 31 cycles |
| In-order-dispatch pipeline，**有** forwarding | 25 cycles |
| **Out-of-order** dispatch pipeline，有 forwarding | **20 cycles** |

> 可以看到：光是允許 out-of-order dispatch，就比 in-order + forwarding 又再省下 5 個 cycle，這就是 latency tolerance 帶來的實際效益。

---

### 動手跑一次 Tomasulo's Algorithm 的模擬
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/31da427e-8e0c-422e-89a7-8344760c842a" />


課程用下面這組指令，實際逐個 cycle 模擬 Tomasulo's Algorithm 的運作：

```
MUL R1, R2 -> R3
ADD R3, R4 -> R5
ADD R2, R6 -> R7
ADD R8, R9 -> R10
MUL R7, R10 -> R11
ADD R5, R11 -> R5
```

模擬所需的硬體元件：

* **Register Alias Table（RAT）**：每個架構暫存器的 Valid / Tag / Value
* **Reservation Stations**：ADD 單元跟 MUL 單元各自有自己的保留站（entry 命名為 `a, b, c, d` 給 ADD，`x, y, z, t` 給 MUL）
* **Common Data Bus**：ADD 跟 MUL 各自有自己的 tag/value 廣播匯流排

#### 模擬過程中的幾個關鍵觀察點

* **Cycle 2**：第一條 `MUL` 被 decode，檢查保留站空間（有，是 `x`）→ 把來源暫存器內容（或其 tag）放進 RS `x` → 把目的暫存器 `R3` 重新命名為 `x`（代表 `R3` 的新值將來自 RS `x`）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b3f2a33f-272e-4617-a136-5d945e5b4f9b" />


* **Cycle 3**：`MUL` 在 RS `x` 裡開始執行；同時第二條 `ADD` 被 decode 並分配到 RS `a`，把目的暫存器 `R5` 重新命名為 `a`
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1d99240b-7d8f-4cc1-aead-b8a0157199ed" />


* 中間有些指令因為來源運算元還沒 ready，會在保留站裡持續等待（例如需要等 `MUL` 算完、把 tag `x` 廣播出來後才能繼續）——這正是「Wakeup」機制：保留站裡等待的指令持續比對廣播出來的 tag，比對成功就把值抓進來、檢查是否已經全部齊全
* **特別值得注意的細節**：`R5` 在這段程式裡**被重新命名了兩次**（先被第 2 條 `ADD` 命名一次，之後又被最後一條 `ADD` 命名一次）——這正是 Register Renaming 在實務上處理 Output Dependence 的具體展現：兩次寫入 `R5` 各自拿到不同的 tag，彼此互不干擾
* 指令完成執行後，會搶 CDB 把自己的 tag 跟運算結果一起廣播出去，讓所有在等這個 tag 的保留站跟 register file 同時接收、更新
* 整個模擬跑到 **Cycle 20** 時，最後一條指令才真正寫回結果——跟第 10 節表格算出來的「Out-of-order dispatch pipeline：20 cycles」完全吻合
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f43baf57-c19b-4159-8b1a-473872f3cb84" />


---

### 幾個關於硬體實作的思考題
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8307dd6b-a7a7-4e81-a537-f1dafaf740c5" />


* **要做 tag 廣播與 value 擷取，硬體上需要什麼？**
  * 答案：Wires、Comparators（比較器）、Logic（邏輯閘）——用來判斷值是否 valid、用來喚醒（wake up）一條指令
* **Tag 一定要等於保留站 entry 的編號嗎？**
  * 不一定，只要是獨一無二、能把「生產者」跟「消費者」串接起來的名稱都可以
* **什麼東西可能變成 critical path（關鍵路徑）？**
  * `Tag 廣播 → Value 擷取 → 指令被喚醒` 這一整條鏈路
* **怎麼縮短這條 critical path？**
  * 做更多層的 pipelining，以及搭配 prediction（預測）機制

#### Dataflow Graph（資料流圖）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a18671cc-7ab3-432c-afe4-6bacd10a77ea" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4dd8a103-98d6-4993-a088-39f2274b7a81" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/96d96e1a-df51-45dd-93c0-33bf774e976a" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7897f107-5e91-4f13-a69b-d525728ad71d" />


* 課程指出：只要觀察某個 cycle 當下的 RAT 與保留站狀態，其實可以「逆向工程」還原出這段程式對應的 dataflow graph（資料與運算之間的相依關係圖），這正好呼應了 Out-of-Order Execution 本質上就是在動態建構程式的 dataflow graph。
<img width="1211" height="1079" alt="image" src="https://github.com/user-attachments/assets/7f26af50-8054-4ead-ba85-e2a495294d79" />


---

### 更多需要考慮的設計抉擇
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8fc3b869-3e80-44e8-ac53-ef344ffbe1c0" />


* **保留站的 entry 什麼時候該被釋放（deallocate）？**
* **保留站應該是每個 functional unit 各自獨立（distributed），還是全部共用一個集中式（centralized）的池子？**
  * 牽涉 Centralized vs. Distributed 的設計取捨
* **保留站跟 ROB 應該各自儲存實際的資料值，還是應該有一個集中式的 Physical Register File 統一存放所有資料值？**
  * 這個問題在第 15 節會有具體答案
* **指令究竟是在哪個精確的時間點廣播自己的 tag？**

（還有許多其他 OoO 引擎的設計細節，這裡只列出課程提到的幾個方向）

---

### Out-of-Order Execution 加上 Precise Exceptions
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/212deb9e-f1eb-4ce1-984b-1dbbd2896dba" />


結合上一堂課的內容，具體做法是：

* 用 **Reorder Buffer（ROB）** 來把指令重新排回程式順序，再正式提交到 architectural state
* **RAT（也稱為 frontend register file）** 在指令「執行完成」時就會更新——這是給後面指令快速拿到最新（但還是投機性）的值用的
* 另外維護一份獨立的 **Architectural Register File**，只有在指令「retire（真正是機器裡最舊的，且已經執行完成）」時才會更新——**architectural register file 永遠按照程式順序更新**
* 若發生 exception：
  1. Flush 整條 pipeline
  2. 把 architectural register file 的內容複製回 frontend register file（RAT），讓前端狀態回到跟架構狀態一致

---

### 問題：資料值被重複存放在太多地方（Value Replication）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/43ff29ba-5517-4b56-b83e-9844afd69bf9" />


在前一節的設計裡，同一個資料值可能同時存在於：**保留站、ROB、Frontend Register File、Architectural Register File** 好幾個地方，造成大量重複（value replication），浪費硬體與頻寬。

#### 解法：改用一個集中式的 Physical Register File（PRF）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3ee34d2c-7c68-42c4-8a54-bbde99d1cb42" />


* 保留站跟 ROB 裡**不再直接存放實際的資料值**，而是**存放指向 PRF 裡某個實體暫存器（Physical Register, PR）的指標（pointer）**
* 維護兩份「暫存器對照表（Register Map）」，裡面存的都只是指標，而不是真正的資料：
  * **Frontend / Future Register Map**：用於 renaming，指向「最新、投機性」的值
  * **Architectural Register Map**：用於維護 precise state，指向「已經確認無誤」的值
* 實際資料只在 **PRF** 裡存一份，避免到處複製

#### 搭配 PRF 之後的流程
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7c061a60-462b-4331-ba00-53b2a1ed1614" />


1. **Decode/Rename 時**：分配一個新的目的 PR（DestPR）給目的暫存器，並更新 Frontend Register Map
2. **執行前**：到 PRF 裡讀出來源運算元真正的值
3. **執行完成後**：把結果寫回 PRF 裡對應的 PR
4. **Retirement 時**：才用這個 DestPR 去更新 Architectural Register Map

> 絕大多數現代處理器都採用這種設計：ROB 負責維持指令的 in-order retirement，一個集中式 Physical Register File 統一存放所有（investigative 與 architectural）的暫存器資料，整數與浮點通常還是分開各自一份 PRF。這個設計完全避免了前一節「資料值到處複製」的問題。

---

### 真實處理器範例（課程點名列出，點到為止）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c5d4e7b0-8c7b-4fc9-90e6-a44d1e3c715b" />


* **Intel Pentium Pro（1995）**：最早採用 Out-of-Order 的消費級處理器之一
* **Intel Pentium 4（2000）**：有自己的 OoO 微架構設計（NetBurst）
* **Alpha 21264**
* **MIPS R10000**
* **IBM POWER4**：雙核心、out-of-order，每個核心有 100-entry 的 instruction window，8-wide 的 instruction fetch/issue/execute，混合式（local+global）分支預測器，1.5MB 8-way L2 cache，並有積極的 stream-based prefetching
* **IBM POWER5**
* **AMD Zen2（2019）**
* **Apple M1 FireStorm（2020）**

---

### 本堂課重點概念總整理（Summary of OOO Execution Concepts）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6e79a771-dee8-4174-906c-3c901a0d80fb" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/badb05ef-b099-4736-83d4-0ae6e1525e6c" />


* **Register Renaming**：消除假性相依（anti / output dependence），並且把「資料的生產者」跟「消費者」串連起來
* **Reservation Stations 的緩衝機制**：讓獨立指令不會被卡住的指令擋住，可以繼續往前推進
* **Tag Broadcast**：讓指令之間可以互相「溝通」某個值是否已經算好、準備好了
* **Wakeup and Select**：讓指令真正能夠以 out-of-order 的順序被 dispatch 出去

---

### Out-of-Order Execution 的本質：Restricted Dataflow（受限的資料流）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/bdcff151-7701-41e6-ab2c-ec00d8b05fab" />


* 一個 OoO 引擎，其實就是在**動態建構程式一部分的 dataflow graph**
* 這個 dataflow graph 的範圍，被限制在所謂的 **Instruction Window（指令視窗）** 之內
  * Instruction Window：所有「已經 decode、但還沒 retire」的指令集合
* 留給大家思考的問題：
  * 能不能對整個程式都這樣做？為什麼會想要這樣做？
  * 換句話說：怎麼樣才能擁有一個很大的 instruction window？
  * 用 Tomasulo's Algorithm 能有效率地做到這件事嗎？
* **延遲容忍度的極限**：如果某條指令要花到 1000 個 cycle 才能完成，機器需要繼續 decode 多少條後續指令，才能一直找到獨立的工作來做？——**真正限制 Tomasulo's Algorithm 延遲容忍能力的關鍵，就是 Instruction Window 的大小**（能同時容納多少「已 decode 但未 retire」的指令）

---

[回目錄](#toc)

---
<a id="m10d06"></a>

## 2026 年 10 月 6 日

## 今日進度：
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L15](https://www.youtube.com/watch?v=5kGI2EHURSY&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=18)


## 關鍵知識/詞彙：
### 留給大家思考的問題（Questions to Ponder）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8388cb86-6efd-4484-b0ff-f5966628782f" />


* **為什麼 OoO 執行是有益的？**
  * 核心答案：**Latency tolerance（延遲容忍）**——藉由同時執行獨立的運算，容忍多週期運算帶來的延遲
  * 反問：如果所有運算都只要 1 個 cycle，OoO 還有意義嗎？
* **如果一條指令要花 1000 個 cycle 呢？**
  * 要繼續不斷 decode 新指令、不讓 pipeline 停下來，需要多大的 instruction window？
  * OoO 究竟能容忍多少 cycle 的延遲？
  * **真正限制 Tomasulo's Algorithm 延遲容忍能力的關鍵，就是 Instruction Window 的大小**——也就是機器裡能同時容納「已 decode 但未 retire」的指令數量

---

### Out-of-Order Execution 的優缺點整理
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7e7663f7-395f-4e0c-985b-5eb5131dbede" />


**優點**

* **Latency tolerance**：允許獨立指令在長延遲運算存在的情況下依然能執行完成，效能比 in-order 執行更好
* **Irregular parallelism（不規則並行性）**：能動態找出並利用程式裡的平行運算機會，這種平行性在不規則的程式碼裡，靜態（編譯時期）很難找到或利用

**缺點**

* **複雜度更高**：可能拉長 critical path 延遲，進而影響 clock cycle time
* **需要更多硬體資源**

> 複習公式：整個程式的執行時間 = `{指令數} x {平均 CPI} x {clock cycle time}`

---

### Instruction-Level Concurrency 的其他方法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1b9b61b7-9c16-47cc-aab8-ead999ae4b9b" />


除了前面講的 Pipelining 與 Out-of-order Execution，課程列出整個 ILP（Instruction-Level Parallelism）家族的方法：

* Pipelining
* Fine-Grained Multithreading
* Out-of-order Execution
* **Dataflow（在 ISA 層級）**
* **Superscalar Execution**
* VLIW（Very Long Instruction Word）
* SIMD Processing（向量/陣列處理器、GPU）
* Decoupled Access Execute
* Systolic Arrays

這堂課接下來詳細展開其中兩個：**Dataflow** 跟 **Superscalar Execution**。

---

### Dataflow（資料流）：挖掘不規則並行性

#### 核心概念
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f465017e-d623-4f75-be6f-3ff2a962330f" />

* **資料是否就緒，決定了執行順序**（而不是程式裡寫的先後順序）
* 一個 dataflow node（節點）只要它的來源都準備好了，就會「觸發（fire）」執行
* 整個程式可以被表示成一張「dataflow graph（資料流圖）」，由一堆節點組成

#### 在不同層級的成敗

* **Dataflow 在 ISA 層級**（也就是直接把 dataflow 模型暴露給程式設計者/編譯器）**並沒有特別成功**
* **Dataflow 在 microarchitecture 層級的實作**（也就是硬體內部偷偷用 dataflow 方式調度，但對外仍然維持 von Neumann 的循序語意）**非常成功**——**Out-of-order Execution 正是最具代表性的例子**
* 近期：把 Dataflow 的概念拿去映射（map）到可重組硬體（如 FPGA）上，也有不錯的成功案例

#### ISA 層級的設計取捨：要不要有 Program Counter？
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a3b47647-7a58-49eb-ae56-7d44124036a0" />


| 選擇 | 特性 |
|---|---|
| **有 PC**（Control-driven，循序執行） | 指令是因為「PC 指到它」才被執行；PC 會自動依序往下走（除了控制流指令會改變它）——也就是傳統循序執行模型 |
| **沒有 PC**（Data-driven，平行執行） | 指令是因為「所有運算元的值都已經準備好」才被執行——也就是 dataflow 模型 |

這個選擇牽涉到許多高層次的取捨：對一般程式設計師來說好不好寫？好不好編譯？能不能有效挖掘平行性？硬體複雜度如何？

#### ISA 層級 Dataflow 的優缺點
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/df045c21-1c72-4c2f-b609-f219096c688f" />


**優點**

* 非常擅長挖掘「不規則」的並行性
* 只有真正的資料相依才會限制處理順序（真正做到「資料準備好就做」）
* 能比 von Neumann 模型暴露出更多的平行性

**缺點**

* **沒有精確的狀態語意（no precise state semantics）**：debug 非常困難、中斷/例外處理也非常困難
* 硬體額外開銷龐大（需要大量的 tag 比對、data/tag 儲存）
* 平行度可能「太多」，反而需要額外機制去控制平行度
* 如何支援可變（mutable）的資料結構，也是個尚待解決的問題

#### ISA 層級 與 Microarchitecture 層級的取捨，其實是同一組取捨的不同層次
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/10d5687b-019f-4dd6-9ba3-7481bf1084ee" />


* **ISA 層級**：決定「程式設計師看到的」是循序控制流（control-flow）還是資料流（dataflow）執行順序
* **Microarchitecture 層級**：決定「硬體底層實際上」用什麼順序去執行指令
  * 只要硬體最終呈現給軟體的結果，仍然遵守 ISA 規定的語意（即程式設計師該看到的循序結果），**microarchitecture 內部其實可以用任何順序去真正執行指令**——這正是 OoO 執行能夠存在的根本原因

#### 延伸閱讀
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/70a1721f-7b3e-4cf2-bcde-0c8eae6535c2" />


* Dennis and Misunas, *A preliminary architecture for a basic data-flow processor*, ISCA 1974
* Gurd et al., *The Manchester prototype dataflow computer*, CACM 1985
* **Restricted Dataflow 的歷史文獻（HPS 系列）**：
  * Patt, Hwu, Shebanow, *HPS, a new microarchitecture: rationale and introduction*, MICRO 1985
  * Patt et al., *Critical issues regarding HPS, a high performance microarchitecture*, MICRO 1985
  * Hwu and Patt, *HPSm, a high performance restricted data flow architecture having minimal functionality*, ISCA 1986

---

### Superscalar Execution（超純量執行）

#### 核心想法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4691d194-fa31-43d9-a8a6-cb58efe71c28" />


**一個 cycle 內同時 Fetch、Decode、Execute、Retire 多條指令**（N-wide superscalar，代表一個 cycle 可以處理 N 條指令）。

* 需要額外的硬體資源才能做到這件事
* 硬體必須在「同時被 fetch 進來的多條指令之間」做相依性檢查（dependence checking）

#### Superscalar 跟 Out-of-order 是互相獨立（orthogonal）的概念

兩者可以自由組合，理論上有四種處理器：

| | Scalar（純量） | Superscalar（超純量） |
|---|---|---|
| **In-order** | 傳統 in-order 處理器 | In-order Superscalar |
| **Out-of-order** | 傳統 OoO 處理器（如前兩堂課講的） | OoO Superscalar（現代高效能處理器主流） |

#### In-Order Superscalar 範例：理想狀況（IPC = 2）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f58423f1-dbea-4e67-871e-49479c925534" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/442ab736-863e-4cf0-bbb3-fe368515220b" />


用一組 6 條指令、彼此沒有相依關係的程式（`lw, add, sub, and, or, sw`），在一個「理想 IPC = 2」的 in-order superscalar 處理器上執行：

* 因為指令之間彼此獨立（沒有資料相依），兩條兩條一組依序送進 pipeline
* 結果：**6 條指令，3 個 cycle 就發射（issue）完畢，實際 IPC 確實達到理想值 2**

#### In-Order Superscalar 範例：有相依關係時（IPC 掉到 1.2）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8f47f533-b8c0-44d6-b1e3-96c711917b8b" />


同樣是 6 條指令，但這次彼此之間有資料相依（例如後面的指令要用到前面指令剛算出來的值）：

* 因為是 **in-order** 架構，一旦某條指令要等它的來源值，連帶讓同一組裡「原本可以先發射」的指令也被迫一起卡住
* 結果：**理想 IPC 仍是 2，但實際只達到 IPC = 1.2**（6 條指令，花了 5 個 cycle 才發射完）
* 投影片留了一個思考題：**能不能把這些指令重新排序，讓 IPC 回到 2？**（提示：這正是編譯器指令排程 / 或改用 OoO 硬體可以解決的問題）

---

### 複習：處理資料相依的六種根本方法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9993a6e5-a734-4a91-9e61-4d2462764c35" />


課程在這裡總結了處理 **flow dependence（資料流相依）** 的六種基本手段：

1. **偵測後乾等**：偵測到相依，就等到值真正出現在 register file 裡才繼續（最笨的做法）
2. **偵測後轉送（forward/bypass）**：偵測到相依，直接把資料旁路轉送給需要它的指令
3. **軟體層級直接消除相依**：在編譯時期就重新安排好，硬體完全不需要偵測
4. **偵測後把它移到旁邊，讓獨立指令先走**：也就是 Out-of-order Execution 的做法（Reservation Station）
5. **預測需要的值，先投機（speculatively）執行，之後再驗證**：即 Value Prediction
6. **乾脆做別的事（Fine-grained multithreading）**：不需要偵測，直接切去跑別的執行緒的指令

> Superscalar 處理器可以同時綜合運用以上全部六種手段。

---

### Superscalar Execution 的優缺點
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/26866063-e36f-429e-b8cb-a23240f2606e" />


**優點**

* 更高的指令吞吐量（throughput）
* 更高的 IPC（instructions per cycle），也就是更低的 CPI

**缺點**

* 相依性檢查的複雜度更高：需要在「同時處理的多條指令之間」做相依性檢查；若是 OoO 處理器，Register Renaming 的複雜度也會跟著提高；同樣可能拉長 critical path、影響 clock cycle time
* 需要更多硬體資源

> 同樣複習公式：整個程式執行時間 = `{指令數} x {平均 CPI} x {clock cycle time}`

---

### 真實處理器的歷史脈絡（課程點名列出，依時間排序）

| 處理器 | 年份 | 類型 |
|---|---|---|
| Intel Pentium | 1993 | In-Order Superscalar |
| Alpha 21164 | 1995 | In-Order Superscalar |
| Intel Pentium Pro | 1995 | **Out-of-Order + Superscalar**（業界第一批同時具備兩種特性的處理器之一） |
| Alpha 21264 | 1998 | Out-of-Order + Superscalar |
| Intel Pentium 4 | 2000 | Out-of-Order + Superscalar |
| AMD Zen / Zen2 | 2019 | 現代 Out-of-Order Superscalar |
| Apple M1 Firestorm | 2020 | 現代 Out-of-Order Superscalar |
| Intel Lioncove | 近期 | 現代 Out-of-Order Superscalar 設計代表 |

> 可以看出一個明顯的歷史趨勢：**1990 年代前半，處理器先學會 Superscalar（一次處理多條指令）；到了 1995 年左右的 Pentium Pro，才真正把 Out-of-order 跟 Superscalar 結合在一起**，而這個組合從此之後一路成為高效能處理器的標準做法，延續至今天的現代處理器設計。
---
### 複習：什麼是 Control Dependence
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7d1e3a9f-e709-48b1-9403-38fc00aebf8f" />


* 每個 cycle，pipeline 都要知道「下一個要 fetch 的指令位址（PC）是什麼」
* **所有指令其實都「控制相依」於前一條指令**——因為要先知道前一條指令是什麼，才能決定下一個要抓的 PC
* 如果 fetch 到的是「非控制流指令」：下一個 PC 很簡單，就是「目前位址 + 指令長度」
* 如果 fetch 到的是「控制流指令（branch）」：下一個 PC 要怎麼決定？
* 更根本的問題：**我們甚至要先知道「這條指令是不是一個 branch」才能決定怎麼處理它**

---

### Branch 的五種類型
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b30b846c-f728-4e5c-8f3a-5dbf5307e4b0" />


| 類型 | Fetch 當下的方向 | 可能的下一個 fetch 位址數量 | 什麼時候才能確定下一個 fetch 位址 |
|---|---|---|---|
| Conditional（條件分支） | 未知 | 2 個 | Execution 階段（取決於暫存器內容） |
| Unconditional（無條件分支） | 永遠 taken | 1 個 | Decode 階段（PC + offset） |
| Call（呼叫函式） | 永遠 taken | 1 個 | Decode 階段（PC + offset） |
| Return（返回） | 永遠 taken | 很多個 | Execution 階段（取決於暫存器內容） |
| Indirect（間接跳轉） | 永遠 taken | 很多個 | Execution 階段（取決於暫存器內容） |

> 不同類型的分支，需要用不同的方式處理。

要判斷這三個指標，不需要硬背，而是要看指令的「邏輯語義（語法）」**、**「目標位址的編碼方式」**，以及**「計算位址所需的資料在哪個階段準備好」。

---

#### 如何知道「Fetch 當下的方向 (Direction)」？
看這條指令「跳轉是否帶有條件」：

#### 1. ** 未知（Unknown）**：**條件分支（Conditional Branch）**
* 如 `beq r1, r2, label`（如果 $r_1 == r_2$ 才跳轉）。在 Fetch 當下，硬體還沒讀取暫存器也沒做比較，所以不知道會跳還是不跳。

#### 2. **永遠跳轉（Always Taken）**：**無條件分支 / Call / Return / Indirect**

* 如 `j label`、`call func`、`ret` 等。這些指令在語義上就是「只要遇到就必須跳轉」，因此 Fetch 當下方向是 $100\%$ 確定的。
---

#### 如何知道「可能的下一個 Fetch 位址數量」？
看指令的「目標位址（Target Address）是如何獲得的」：

#### 1. **2 個**（條件分支 Conditional）
* 只有兩種可能：**不跳轉**（$ \text{PC} + \text{指令長度}$ ）或 **跳轉**（$ \text{PC} + \text{offset} $）。

#### 2. **1 個**（無條件分支 Unconditional / Call）
* 跳轉目標位址直接寫死在指令內部的常數（Offset）中，即 $ \text{PC} + \text{offset} $ ，所以**只有唯一的固定目標位址**。
  
#### 3. **很多個（Many）**（Return / Indirect）
* 跳轉目標位址存在**暫存器**或**記憶體/堆疊**中（例如 `jr $ra` 或 `jmp [eax]`）。因為暫存器裡的數值在程式執行時會隨時改變，理論上可以指向記憶體中的任意位址，所以有無限多種可能。
---

#### 如何知道「什麼時候才能確定下一個 Fetch 位址」？
看計算出正確 PC 位址「最晚需要拿到什麼資料」：

#### * **Decode 階段（解碼階段）**：
1. * **所需資料**：只需要指令本身的 **PC 與常數（Offset）**。
2. * **適用類型**：Unconditional、Call。
3. * **原因**：硬體只要在 Decode 階段把指令解碼，拿到裡面的 Offset 並加上 PC，就能算出目標位址。

#### * **Execution 階段（執行階段）**：
1. * **所需資料**：需要 **ALU 計算結果** 或 **讀取暫存器（Register Dependency）**。
2. * **適用類型**：
	* **Conditional**：需要等 EX 階段的 ALU 比較完暫存器（如判斷是否相等），才能確定「到底要不要跳」。
	* **Return / Indirect**：需要等到 EX 階段（或 ID 階段讀完暫存器）才能拿到暫存器內部儲存的真實位址。
---

#### 邏輯總結速查表

| 指令類型 | 方向為何是這樣？ | 位址數量為何是這樣？ | 確定時間為何是這樣？ |
| --- | --- | --- | --- |
| **Conditional** | 有條件，Fetch 時還沒比對 -> **Unknown** | 不是跳就是不跳 -> **2 個** | 需要用 ALU 比較暫存器 -> **Execution** |
| **Unconditional / Call** | 無條件，遇到必跳 -> **Always taken** | 目標寫死在 Offset -> **1 個** | 解碼出 Offset 就能算 -> **Decode** |
| **Return / Indirect** | 無條件，遇到必跳 -> **Always taken** | 位址來自暫存器，數值會變 -> **Many** | 需要讀取暫存器數值 -> **Execution** |
---

### 處理 Control Dependence 的六種方法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2e34f3bb-b716-4b3e-8b8a-51617d52b468" />


要維持 pipeline 裡塞滿「正確順序」的動態指令，當遇到控制流指令時，有以下幾種可能的解法：

1. **Stall（停頓）**：停住 fetch，直到確定下一個 fetch 位址為止
2. **Branch Prediction（分支預測）**：直接猜下一個 fetch 位址
3. **Delayed Branching（延遲分支，branch delay slot）**
4. **Fine-grained multithreading（細粒度多執行緒）**：去做別的事
5. **Predicated Execution（條件式執行）**：乾脆消除控制流指令本身
6. **Multipath Execution（多路徑執行）**：如果兩條可能路徑的位址都知道，就兩條都先抓進來

---

### Stall——一個「看似合理」但其實很糟的做法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/aafb9e81-9895-4993-8e22-086b5dc1a1dc" />


用時序圖具體展示：如果每次遇到控制流指令都乾等到確定下一個 PC 才繼續 fetch：

* **會浪費掉 50% 的 cycle 在停頓上**——而且這還只是「非控制流指令」跟「無條件分支」的情況
* **條件分支（conditional branch）的情況只會更糟**，因為它要等到 Execution 階段才能確定方向

---

### Fine-Grained Multithreading（細粒度多執行緒）

#### 核心想法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3ef1bc85-d939-44a8-8caa-86a5701fb431" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c4926a20-0a80-4fe2-a69c-aed1ff46d2df" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/845a161d-1ea5-4f0b-9af7-e77749f7dc92" />


* 每個 cycle 都從「不同的執行緒（thread）」去 fetch 指令，確保同一個執行緒的兩條指令**不會同時出現在 pipeline 裡**
* 硬體需要準備多組 thread context（每個執行緒各自的 PC + register file）
* 各執行緒彼此完全獨立
* 同一個執行緒的下一條指令，要等到前一條分支/指令真正完成後才會被 fetch

#### 優點
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c08dce47-ea0e-4ba3-b8e7-8d4fab33779b" />


* 不需要在同一執行緒內部做控制/資料相依檢查的邏輯（因為同一時間 pipeline 裡只有這個執行緒的一條指令）
* 不需要分支預測邏輯
* 原本會變成「泡泡（bubble）」的 cycle，可以拿去執行別的執行緒的有用指令
* 系統整體吞吐量、延遲容忍度、pipeline 利用率都會提升

#### 缺點

* 額外硬體複雜度：要維護多組硬體 context（PC、register file 等）、還要有挑選執行緒的邏輯
* **單一執行緒的效能會變差**（因為同一個執行緒每隔 N 個 cycle 才會被 fetch 一次）
* 多個執行緒之間會在 cache、記憶體上互相搶資源（resource contention）
* 如果牽涉到 load/store，執行緒之間可能還是需要相依性檢查邏輯

> 歷史範例：CDC 6600（Thornton, 1964）、Sun Niagara（32-way 多執行緒 SPARC 處理器，2005）。

---

### Branch 問題到底有多嚴重

#### 問題背景
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f118c261-1ce0-46a7-b238-4617e222ce80" />


* 控制流指令（分支）佔所有指令的 **15% ~ 25%**
* 在 pipelined 處理器裡，分支指令的「下一個 fetch 位址」沒辦法在 N 個 cycle 內馬上確定（N = 最短的分支解析延遲）
* 如果一次 fetch W 條指令（W-wide superscalar），**一次分支預測錯誤，就會浪費掉 `N x W` 個指令槽位**

#### 具體數字範例
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a5a7fed8-5911-4e86-ac6e-e600eeb19abe" />


假設：`N = 20`（20 級 pipeline）、`W = 5`（5-wide superscalar fetch）、每 5 條指令就有 1 條是分支（每個 5 指令區塊結尾都是分支），要 fetch 500 條指令：

| 預測準確率 | 計算方式 | 總 cycle 數 | 額外多 fetch 的指令比例 |
|---|---|---|---|
| 100% | `100`（全部都在正確路徑上） | 100 cycles | 0%，IPC = 500/100 |
| 99% | `100 + 20*1` | 120 cycles | 多 fetch 20% |
| 90% | `100 + 20*10` | 300 cycles | 多 fetch 200% |
| 60% | `100 + 20*40` | 900 cycles | 多 fetch 800% |

> 這個表格清楚顯示：**預測準確率每下降一點點，浪費掉的工作量會急遽暴增**——這就是為什麼分支預測的準確度對效能影響如此巨大。

---

### Branch Prediction（分支預測）核心概念
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d760d80a-f31f-4f5b-ac8b-153896758ad2" />


* **想法**：直接「猜」下一個要 fetch 的指令位址，正確的話完全不會浪費任何 cycle
* 用一個簡單例子展示：有分支預測時，12 cycle 就能跑完的工作，沒有分支預測（stall 到底）的話需要更多 cycle

#### 預測錯誤的代價（Misprediction Penalty）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/09f56403-51e6-4739-b130-7a54a732c69f" />


* 一旦預測錯誤，就必須把「沿著錯誤路徑已經 fetch 進來的指令」**全部 flush（清掉）**，並重新從正確的位址開始 fetch
* 這個清空重來的過程，正是分支預測錯誤帶來的效能損失（penalty）

---

### 最簡單的預測方式：永遠猜 `NextPC = PC + 4`
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1edf8221-7212-4e6b-a1ab-08d49f21fd93" />


* 永遠預測「下一條循序指令」就是下一個要執行的指令（這也是一種「下一個 fetch 位址預測」、也是一種「分支預測」的形式）

#### 怎麼讓這個簡單策略更有效？
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/bc74e409-dda7-4d4e-9f4b-1ebf65979c21" />


**想法：盡量提高「下一條循序指令真的就是下一個要執行的指令」這件事發生的機率**

* **軟體面做法**：重新安排程式的控制流圖（control flow graph），讓「比較可能發生」的那條路徑，被排在分支的 **not-taken（不跳轉）** 路徑上
  * 參考：Pettis & Hansen, *Profile guided code positioning*, PLDI 1990（profile-guided code positioning）
* **硬體面做法**：把實際執行過的指令軌跡快取起來（Trace Cache）

#### 另一個讓它更有效的方向：乾脆減少控制流指令本身

1. **合併條件判斷（predicate combining）**：去掉不必要的控制流指令，只測試一次
2. **Predicated Execution（if-conversion）**：把控制相依直接轉換成資料相依

#### Pipeline 時序圖：永遠猜 PC+4 的運作方式
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5c0f8e4c-86c9-4702-8730-087ac67d6d8d" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2a0e26dd-0a03-4de1-973c-6ba555fc0655" />


* 每個 cycle 正常依序 fetch（`PC`、`PC+4`、`PC+8`...）
* 當某條指令（`Insth`）在 ALU 階段被判定是分支、且算出真正的分支條件與目標位址之後：
  * 若猜對了，什麼事都不用做
  * 若猜錯了，就要 fetch 真正的分支目標（`Insttarget`），並且把「從 `Insth` 之後、沿著錯誤路徑已經抓進來的所有指令」全部 flush 掉

---

### 效能分析：CPI 計算範例
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a4140389-9297-4af2-92a5-89e9457a36c8" />


假設：沒有資料相依造成的停頓；20% 的指令是控制流指令；其中 70% 的控制流指令實際上會 taken（跳轉）；猜錯分支的代價是 **2 個 bubble**。

```
CPI = 1 + (0.20 * 0.70) * 2
    = 1 + 0.14 * 2
    = 1.28
```

> 公式結構：`CPI = 1 + (猜錯的機率) x (猜錯的代價)`

**思考題**：我們能不能想辦法降低這個公式裡的任何一項（猜錯機率 或 猜錯代價）？

---

### 降低 Misprediction Penalty 的做法：提早解析分支
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c6e49179-d559-46c8-82d5-b826407c7e06" />


* **想法**：把「計算分支條件與目標位址」這件事，提早搬到 **Decode 階段** 就完成，而不是拖到 Execute 階段才知道
* 這樣一來，猜錯分支的代價（要 flush 掉的指令數）就會變少
* 重新計算 CPI：

```
CPI = 1 + (0.20 * 0.70) * 1 = 1.14
```

* 跟前一節的 `1.28` 相比，光是把分支解析提早一個階段，就讓 CPI 下降了不少
* 投影片也拋出一個思考題：**提早解析分支真的是個好主意嗎？**（提示：這可能需要在 Decode 階段就加入額外的相依性偵測邏輯，增加該階段的複雜度與硬體成本，屬於設計上的 trade-off）

---

### 進階 Branch Prediction：要預測三件事
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6d73e4d5-ac97-4b8b-ac87-9cf346d81d0f" />


要讓分支預測在 Fetch 階段就真正生效（完全不浪費 cycle），需要同時預測三件事：

1. **這條被 fetch 的指令是不是一個 branch？**
2. **（條件分支的）跳轉方向**：要 taken 還是 not-taken？
3. **分支目標位址**（如果是 taken 的話）

#### 關鍵觀察：目標位址通常不會變

* 對同一個 conditional direct branch 而言，**不同次執行時，目標位址通常是一樣的**
* 解法：把「上次執行時算出來的目標位址」記住，下次用同一個 PC 去查表就好
* 這個查表結構叫做 **Branch Target Buffer（BTB）**，也叫 Branch Target Address Cache

#### Fetch 階段的實際運作（搭配 BTB 與方向預測器）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/128c7116-535c-44a7-829d-28f84e685458" />


* 用目前的 PC，同時查詢「方向預測器（是否 taken？）」與「BTB（目標位址是什麼？）」
* 如果方向預測器說會 taken、且 BTB 裡有命中（hit）對應的目標位址，下一個 fetch 位址就直接用 BTB 查到的目標位址；否則就照常用 `PC + 指令長度`

#### 更進階的方向預測：加入分支歷史
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/160109fa-08fc-469a-b49b-ea16a4f55f8d" />


* 除了單純查表，還可以加入 **Global branch history（全域分支歷史）**，把它跟 PC 做 XOR 等運算後，再去查方向預測器與 BTB——讓預測器能考慮到「最近幾次分支的走向模式」，藉此提高準確度

#### 三件事分別怎麼達成
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/56a2255f-0222-4134-bad4-1b469a67421d" />


1. **這是不是 branch？**
   * 可以用 BTB 來判斷：如果 BTB 針對這個 PC 有回傳目標位址，就代表它是分支
   * 或者，可以直接在 instruction cache/memory 裡存一些「分支相關的 metadata bits」（等於是部分預先解碼）
2. **方向預測**：這是接下來的重點主題（下一節開始介紹各種方案）
3. **目標位址**：靠 BTB 達成

---

### 分支方向預測（Direction Prediction）的各種方案

#### 編譯時期（Static，靜態）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1f4ea867-41e1-4848-bf48-265002784120" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b3c696ca-997e-413b-9e75-a7229748d16f" />


* Always not taken（永遠猜不跳轉）
* Always taken（永遠猜跳轉）
* BTFN（Backward Taken, Forward Not taken：往回跳的猜 taken，往前跳的猜 not-taken）
* Profile-based（根據程式剖析資料，猜「比較常見」的方向）
* Program analysis based（根據程式分析結果來猜方向）

#### 執行時期（Dynamic，動態）

* Last-time prediction（單一位元：用上一次的方向直接當作這次的預測）
* Two-bit counter based prediction（兩位元計數器）
* Two-level prediction（兩層式預測：global 與 local 歷史）
* Hybrid（混合式，結合多種預測器）
* 進階演算法（例如使用 perceptron、geometric history 等）

---

### 靜態分支預測細節
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/91e10340-0311-4bf1-858d-67dc737ed4b5" />


#### Always Not-Taken

* 實作簡單：不需要 BTB，也不需要方向預測邏輯
* 準確率偏低：約 **30% ~ 40%**（針對條件分支）
* 備註：編譯器可以主動把「比較可能發生」的路徑排成 not-taken 路徑，讓這個簡單策略更有效

#### Always Taken

* 不需要方向預測邏輯
* 準確率較好：約 **60% ~ 70%**（針對條件分支）
* 原因：往回跳的分支（loop 迴圈分支）通常都會 taken；「往回跳」的定義是目標位址比分支本身的 PC 還要小

#### BTFN（Backward Taken, Forward Not-taken）

* 把「往回跳的（迴圈）分支」預測為 taken，其餘的分支預測為 not-taken

#### Profile-based（基於剖析資料）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c7dd41a4-8528-4965-a763-efbead8d96e9" />


* **想法**：編譯器透過一次剖析執行（profile run），針對每一個分支各自判斷「比較常見」的方向，並把這個方向編碼成指令格式裡的一個 hint bit

* **優點**：相較於前面幾種「一體適用」的簡單策略，這是針對「每一個分支」各自做預測，如果剖析資料具有代表性，準確率會更高
* **缺點**：
  * 需要在分支指令格式裡額外加 hint bit
  * 準確率高度依賴該分支「動態執行模式」的規律性，例如：
    * 模式 `TTTTTTTTTTNNNNNNNNNN`（前半全 taken、後半全 not-taken）→ 準確率只有 **50%**
    * 模式 `TNTNTNTNTNTNTNTNTNTN`（一跳一不跳交替）→ 準確率一樣只有 **50%**
  * 準確率也高度依賴「剖析時用的輸入資料」跟「實際執行時的資料」有多相似，例如模式 `TTTTTTTTTTTTTTTTTTNN` 若剖析時抓到的多數情況，準確率可以到 **90%**（但如果剖析時剛好抓反，也可能只有 10%）
---
### Register 跟 Memory 的根本差異
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7d939e1e-44a9-400d-af25-b82516d7bec6" />


| 比較項目 | Register | Memory |
|---|---|---|
| 相依關係何時確定 | 靜態就能知道（編譯時期／解碼時就看得出來是哪個暫存器） | 動態才能確定（要等 Load/Store 指令真正算出位址才知道） |
| 狀態大小 | 小（只有幾十個暫存器） | 大（整個記憶體空間） |
| 可見範圍 | 對其他 thread/processor 不可見 | 在共享記憶體多處理器系統裡，是多個 thread/processor 共用的狀態 |

> 正因為這些差異，記憶體的相依性處理，沒辦法直接套用暫存器那套 Register Renaming 的做法。

---

### Memory Dependence Handling 的核心困難
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3e3e1714-e544-41cb-bf16-bd43b045af78" />


* **觀察與問題**：一條 Load/Store 指令的記憶體位址，要等到它真正執行（或至少算出位址）才會知道
* **推論 1**：記憶體位址很難像暫存器一樣做 renaming（因為 renaming 需要事先知道「這是哪個位置」）
* **推論 2**：要判斷兩條 load/store 指令是否存在相依關係，必須等到它們（至少部分）執行完、算出位址之後才能確定
* **推論 3**：當某條 load/store 的位址已經準備好時，系統裡可能還存在著「位址尚未知道」的、比它更舊或更新的其他 load/store 指令

---

### 什麼時候可以排程（schedule）一條 Load 指令？


* **問題核心**：一條比較新（younger）的 load，它的位址可能比一條比較舊（older）的 store 還要早準備好
* 這個問題有個專門的名字：**Memory Disambiguation Problem（記憶體消歧問題）**，也叫 **Unknown Address Problem（未知位址問題）**

#### 三種處理策略
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4d63bb91-7ecf-482e-b42e-e7424c4cd197" />


1. **保守（Conservative）**：讓這條 load 停住，等到前面所有 store 都算出位址（甚至等到它們都 retire）才執行
2. **激進（Aggressive）**：直接假設這條 load 跟那些「位址未知的 store」沒有相依關係，立刻排程執行
3. **智慧型（Intelligent）**：用一個比較精巧的預測器，去預測這條 load 到底是否相依於某個位址還未知的 store

---

### 怎麼偵測 Store-Load 之間的相依關係
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/da801127-520b-407a-b435-8034d4abaee9" />


一條 load 的「是否相依」狀態，要等到前面所有 store 的位址都確定了才能真正知道。硬體有以下幾種做法：

#### 偵測相依性的方式

* **選項一**：乾脆等到前面所有 store 都 commit 完畢（這樣就完全不需要比對位址）
* **選項二**：維護一份「尚未提交的 store 清單」（store buffer），檢查這條 load 的位址是否跟清單裡任何一個 store 的位址相符

#### 決定如何排程 Load 的方式

* **選項一**：假設這條 load 相依於前面所有的 store（最保守）
* **選項二**：假設這條 load 跟前面所有 store 都無關（最激進）
* **選項三**：用預測器去預測這條 load 是否相依於某個尚未完成的 store

---

### Memory Disambiguation：三種做法的優缺點比較
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e72767e2-414e-4223-9536-7189d69b59ae" />


| 做法 | 優點 | 缺點 |
|---|---|---|
| **選項一：假設 load 相依於所有前面的 store** | 不需要任何復原機制（recovery） | 太保守，會不必要地延遲掉那些其實彼此無關的 load |
| **選項二：假設 load 跟所有前面的 store 都無關** | 做法簡單，而且通常這就是最常見的實際情況，無關的 load 完全不會被延遲 | 一旦猜錯，需要復原（recovery）並重新執行這條 load 以及依賴它的後續指令 |
| **選項三：預測 load 是否相依於某個尚未完成的 store** | 準確度較高，因為 store-load 的相依關係通常會隨著時間持續存在（同一組指令反覆執行時，相依模式通常一致） | 猜錯時一樣需要復原／重新執行 |

#### 真實案例

* **Alpha 21264**：一開始先假設 load 是獨立的，之後若發現某條 load 其實跟某個 store 相依，就讓它延遲
* 參考文獻：
  * Moshovos et al., *Dynamic speculation and synchronization of data dependences*, ISCA 1997
  * Chrysos and Emer, *Memory Dependence Prediction Using Store Sets*, ISCA 1998

#### Store Sets 論文的實驗結果（Chrysos and Emer, ISCA 1998）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d5a66a63-3554-4576-a813-625b3fb9476e" />


用多個 benchmark（如 applu、gcc、ijpeg、mgrid、vortex 等）比較三種設定下的 IPC：

* `no speculation`（完全不投機，等於保守做法）：IPC 最低
* `naive speculation`（單純投機，不做預測）：IPC 普遍比不投機好一些
* `perfect`（完美預測，上限值）：IPC 明顯比前兩者高出許多，部分 benchmark（如 fpppp、mgrid、turb3d）差距特別大

**結論**：

* 預測 store-load 相依關係對效能影響很大
* 即使只是簡單的（based on past history）預測器，也能拿到大部分潛在的效能提升——不需要完美預測器才有感

---

### Store 跟 Load 之間怎麼做資料轉送（Data Forwarding）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d341a5c9-25e9-4da1-8329-35b445564491" />


* **前提限制**：記憶體不能被「亂序更新」（不能讓 store 依照完成順序去寫記憶體，否則會破壞程式語意）→ 所有 store 跟 load 指令都必須先緩衝在 instruction window 裡
* 即使已經知道所有前面 store 的位址，仍然有兩個問題要解決：
  1. 怎麼判斷這條 load 究竟是否相依於某個 store？
  2. 如果相依，要怎麼把資料轉送（forward）給這條 load？

#### 現代處理器的解法：LQ（Load Queue）與 SQ（Store Queue）

* 現代處理器用專門的 **Load Queue（LQ）** 跟 **Store Queue（SQ）** 來處理這件事（可以是合併在一起，也可以是 load 跟 store 各自獨立）
* **一條 load 算出位址後，會去搜尋 SQ**：目的是檢查有沒有更舊的 store 寫過同一個位址，如果有，就直接把資料從 SQ 轉送過來，不用等它真正寫進記憶體
* **一條 store 算出位址後，也會去搜尋 LQ**：目的是檢查有沒有已經「搶先讀到舊值」的 load（也就是在這條 store 之前就該讀到這個新值，但卻搶先執行、讀到了舊的錯誤值），一旦發現這種情況，就必須觸發復原機制

---

### 記憶體操作的 Out-of-Order 完成機制
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/09422a59-87c1-415d-a7b7-20a592c871ab" />


* 當一條 **store** 指令完成執行時，把它的位址跟資料寫進自己的 ROB entry（或 SQ entry）
* 當一條之後的 **load** 指令算出自己的位址時：
  1. 用這個位址去搜尋 SQ
  2. 同時用這個位址去存取記憶體（memory/cache）
  3. 最終從「所有寫過這個位址、且比自己舊的指令裡，最年輕（最接近自己）的那一個」拿到正確的值——這個值可能來自 ROB（還沒真正寫進記憶體的 store），也可能直接來自 memory

* 這整套「搜尋邏輯」相當複雜，是用 **CAM（Content Addressable Memory，內容定址記憶體）** 實作的
  * 這裡的「內容」指的是「記憶體位址」，但實際上還需要同時考慮資料大小（size）與指令的新舊順序（age）
  * 這整套機制叫做 **Store-to-Load Forwarding Logic（儲存轉載入的轉送邏輯）**

---

### Store-Load Forwarding 的複雜度來源
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f6029111-1afb-41fe-891a-804692510bf7" />


這套轉送邏輯之所以複雜，是因為它同時牽涉到好幾種搜尋方式：

* **內容定址搜尋（Content Addressable Search）**：依據 load 的位址去搜尋
* **範圍搜尋（Range Search）**：同時考慮 load 跟先前 store 各自的「位址＋資料大小」，因為兩者存取的範圍可能部分重疊而非完全相同
* **依新舊順序搜尋（Age-Based Search）**：為了找到「最後一次寫入」這個位址的指令，必須同時考慮指令的新舊順序

而且，一條 load 最終拿到的資料，可能是**由好幾個不同來源組合而成**：

* Store Buffer（SQ）裡一條或多條 store 的資料
* 直接來自 memory/cache 的資料

---

[回目錄](#toc)

---
<a id="m10d07"></a>

## 2026 年 10 月 7 日

## 今日進度：
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L16](https://www.youtube.com/watch?v=d4SSiWvNnpM&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=20)


## 關鍵知識/詞彙：
### Static Branch Prediction：

#### (III) Program-based（程式分析啟發式）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/dede65cf-a7e2-4790-b27c-bd6b42dcdac2" />


* **想法**：用一些基於程式分析得出的經驗法則（heuristics），靜態地判斷分支方向
* **常見啟發式範例**：
  * Opcode 啟發式：把 `BLEZ`（小於等於零跳轉）預測為 **not-taken**（因為很多程式會用負數代表錯誤值）
  * Loop 啟發式：守衛迴圈執行的分支，預測為 **taken**（也就是預期會進入迴圈執行）
  * 指標或浮點數比較：預測為 **not equal（不相等）**
* **優點**：不需要做 profiling
* **缺點**：啟發式不一定有代表性或準確；仍然需要編譯器分析與 ISA 支援
* 參考文獻：Ball and Larus, *Branch prediction for free*, PLDI 1993（這套方法的誤判率約 20%）

#### (IV) Programmer-based（程式設計師指定）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2be63067-4a63-4a62-a2df-a92ce1bebab6" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/59819a11-1ddd-406c-adfe-3ba5e7cb254f" />


* **想法**：讓程式設計師自己告訴編譯器某個分支「比較可能」往哪個方向走
* **做法**：透過程式語言裡的 **pragma（提示關鍵字）**，標註某個分支是 likely-taken 還是 likely-not-taken
  * 範例：`if (likely(x)) { ... }`、`if (unlikely(error)) { ... }`
  * Pragma 也能用在其他優化提示上，例如 `#pragma omp parallel` 告訴編譯器這段迴圈可以平行化
* **優點**：不需要 profiling 或程式分析；程式設計師可能比其他分析技術更了解自己的程式
* **缺點**：需要程式語言、編譯器、ISA 三方支援；把負擔丟給了程式設計師

#### 所有靜態方法共同的缺點
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d6fb54be-1ba1-498f-ae37-e307019545ce" />


* **三種方法（Profile-based / Program-based / Programmer-based）都可以互相結合使用**
* 但它們有一個共通的根本缺陷：**沒辦法適應分支行為的動態變化**
  * 可以靠 **Dynamic Compiler（動態編譯器，在執行期才產生程式碼）** 稍微緩解，例如 Java 的 JIT（Just-In-Time）編譯器、Microsoft CLR；但動態編譯器本身也有額外負擔（overhead），而且沒辦法做到很細的粒度
  * 真實範例：Apple 的 Rosetta 2 二進位轉譯器、NVIDIA Denver 的動態程式碼優化器，都是這類動態最佳化的實際應用

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/561eef04-9c54-4bfc-aef6-fec4f43cc37a" />

---

### Dynamic Branch Prediction（動態分支預測）總覽
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2a781cb2-8e9e-4209-b9e0-8dcf8fb00431" />


* **想法**：根據「執行期間收集到的動態資訊」來預測分支
* **優點**：
  * 預測依據是該分支「實際執行的歷史紀錄」，能夠適應分支行為的動態變化
  * 不需要靜態 profiling，也就不用擔心 profiling 用的輸入資料跟實際執行資料不具代表性的問題
* **缺點**：
  * 更複雜，需要額外的硬體支援
* **靜態**預測是「**不管歷史，按死板規則盲猜**」；**動態**預測則是「**根據過往戰績，動態調整策略來聰明地猜**」。

---

### Last-Time Predictor（上一次預測器）

#### 核心想法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f68e6dfb-9100-49ed-8796-c498f2d5448f" />

* 猜這次分支會跟它「上一次執行」走同一個方向
* 用每個分支 **1 個 bit**（存在 BTB 裡）記錄上次走的方向

#### 準確率分析

* 會在**迴圈的第一次迭代跟最後一次迭代都猜錯**
* 對一個跑 N 次迭代的迴圈，準確率 = `(N-2)/N`
* **優點**：迭代次數 N 很大的迴圈，準確率趨近 100%
* **缺點**：迭代次數很小、或方向本來就一跳一不跳交替（`TNTNTN...`）的分支，準確率可能掉到 **0%**
* 不論是完全沒紀錄（冷啟動），還是拿著上次離開迴圈留下的 N 紀錄（重複執行），預測器在第 1 次迭代時手上的資訊都是 N（不執行跳轉），但迴圈第 1 次實際需要的都是 T（須執行跳轉），因此第一次迭代必定會猜錯。

#### 實作方式
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c1bc3939-2ce1-4e49-81ba-bde7f59895a9" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f5576599-9c07-4173-a4aa-b65a97b21cca" />


* 用 **BHT（Branch History Table）**：每個 entry 只有 1 個 bit，記錄「上次走的方向」
* 查詢時用 PC（經過 tag/index 處理）去查 BHT，拿到的 bit 就是這次的預測方向
  * 硬體在 Fetch 階段拿當前的 PC 位址去查表，就能一口氣檢索出兩個關鍵資訊：
  	* 方向預測（Taken / Not Taken）：從 BHT 讀出歷史紀錄，決定這次要不要跳轉。
    * 目標位址（Target Address）：從 BTB 讀出如果跳轉的話，下一個 PC 應該換成什麼位址。   
* 每次分支真正執行完之後，用真正的結果去更新 BHT 裡對應的那個 bit

#### 狀態機
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5dcda0f6-aa3c-4bf2-98e5-65791a09e419" />


* 兩個狀態：`predict not taken` 與 `predict taken`
* 只要分支這次的結果跟預測不符，狀態就會立刻切換到另一邊（這正是它準確率不夠穩定的根本原因）

---

### 改良：Two-Bit Counter（兩位元計數器，又稱 Bimodal Prediction）

#### 動機
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f14366d2-acbe-4f30-8665-a84d0bc80dfa" />


* Last-time predictor 的問題：**只要出現一次不同的結果，預測方向就會馬上翻轉**，即使這個分支其實「大部分時候」都維持同一個方向
* **解法**：加入遲滯（hysteresis）機制，不要因為單一一次不同的結果就改變預測

#### 做法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9b3af3e7-f81e-4ef4-83ca-554cafaee515" />


* 每個分支用 **2 個 bit** 來追蹤歷史，而不是只用 1 個 bit
* 等於 taken 跟 not-taken 各自細分成「strongly」跟「weakly」兩種狀態，共 4 種狀態
* 用飽和計數器（saturating counter）的方式運作：數值有上限跟下限

#### 狀態機細節
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4ec872cc-6196-49ae-8c2c-19c050b5dcac" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/69c33115-c3b3-4e02-aedd-d642c3818769" />


四個狀態：`11（strongly taken）→ 10（weakly taken）→ 01（weakly not-taken）→ 00（strongly not-taken）`

* 只有連續 **兩次** 跟預測不符，才會真正把「強預測」改變方向（也就是要先從 strongly 退到 weakly，再出錯一次才會真正翻轉）

#### 準確率
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/37df6653-7d34-48a0-8506-518c35e485b5" />


* 對一個跑 N 次迭代的迴圈，準確率提升到 `(N-1)/N`（比 last-time predictor 的 `(N-2)/N` 好一點）
* 範例：`TTTTTTTTTTTTTTTTTTTN` → 準確率約 95%；`TNTNTNTNTNTNTNTNTNTN`（交替模式）→ 準確率仍然只有約 50%（假設計數器初始化為 weakly taken）

#### 優缺點

* **優點**：準確率比 last-time predictor 更好
* **缺點**：硬體成本較高（但這個計數器可以直接做成 BTB entry 的一部分）

#### 這樣夠好了嗎？
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e702ba1f-bbce-4bfe-b8af-8f2a62cd3adb" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/35670357-4c3a-4439-ac4f-2c50fc3a4d11" />


* 2-bit counter（bimodal prediction）在許多程式上大約可以做到 **85% ~ 90%** 的準確率
* 重新代入 Lecture 15b 的公式，算出在 85%、80% 準確率下，fetch 500 條指令分別要花 400、500 個 cycle（相較 100% 準確率的 100 cycle，代價依然相當可觀）——**說明光靠 2-bit counter 還不夠，需要更聰明的預測器**

---

### 更進一步：Two-Level Prediction（兩層式預測）

#### 動機：兩個「發現」
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a60ade8b-e326-48c3-9309-05cca2bf9029" />


Last-time predictor 跟 2-bit counter 都只利用了「這個分支自己上一次（或最近幾次）」的歷史。還有兩個更深層的相關性可以利用：

1. **發現一（Global branch correlation，全域分支相關性）**：一個分支的結果，可能跟「其他分支」的結果有關連
2. **發現二（Local branch correlation，區域分支相關性）**：一個分支的結果，可能跟「自己過去更久以前」的歷史有關連（不只是「上一次」）

> 參考文獻：Yeh and Patt, *Two-Level Adaptive Training Branch Prediction*, MICRO 1991

---

### Global Branch Correlation（全域分支相關性）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e23dc428-e85c-47b5-8341-f631e7d5344c" />

* 執行路徑上「最近執行過的那些分支」的結果，會跟「下一個分支」的結果產生關聯
* 範例邏輯：如果前一個分支 not-taken，下一個也 not-taken；如果前一個 taken，下一個一定 not-taken（取決於實際程式邏輯）
* 更具體的例子（三個分支 X, Y, Z）：如果 Y 跟 Z 都 taken，則 X 也 taken；如果 Y 或 Z 任一個 not-taken，則 X 也 not-taken
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9d5b962d-6f37-4892-83ba-1bab5776f03a" />


#### 真實程式範例（Eqntott, SPEC'92 workload）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ed6792fa-cf68-4352-b5af-ac280f4f0838" />


```c
if (aa == 2)        // B1
    aa = 0;
if (bb == 2)         // B2
    bb = 0;
if (aa != bb) {       // B3
    ...
}
```

* 如果 `B1` taken（代表到 `B3` 時 `aa == 0`）、`B2` 也 taken（代表 `bb == 0`），那麼 `B3` 一定是 **not-taken**（因為 `aa == bb == 0`）
* 這個例子具體展示了「前面分支的結果」如何直接決定「後面分支」的結果

#### 怎麼實際捕捉這個相關性
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/87f88965-4a66-40ed-a3b5-c06be3036f0b" />


* **想法**：把每個分支的結果，跟「全部分支的全域 T/NT 歷史」綁在一起，根據「上次遇到同樣的全域歷史時，這個分支走的方向」來做預測
* **實作方式**：
  * **Global History Register（GHR）**：一個暫存器，追蹤最近 N 次分支的 taken/not-taken 結果
  * **Pattern History Table（PHT）**：用 GHR 的值去索引的一張表，表裡存的是「上次遇到這個 GHR 值時，分支真正走的方向」（用 2-bit counter 實作）
  * GHR 負責追蹤並提供近期的歷史數據；PHT 則利用這份數據去索引出該情境下的「預測方向」。
* 這就是所謂的 **Global History/Branch Predictor**，用了兩層歷史：第一層是 GHR 本身，第二層是「在那個 GHR 值底下」記錄的結果

#### Two-Level Global Branch Prediction 的具體結構
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a89e7edb-6da9-4470-ac5c-2289602b0171" />


* **第一層**：N-bit 的全域分支歷史暫存器（Global Branch History Register），記錄最近 N 個分支的方向
* **第二層**：一張飽和計數器表（PHT），用第一層的歷史值當索引，取得「上次遇到這個歷史值時，該分支走的方向」

#### 真實案例：Intel Pentium Pro 的分支預測器
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/85750eb6-3bcb-4e2a-9607-abe04462636e" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5bcd7b1f-6c19-4694-9810-b56a5ace829d" />


* 採用 Two-Level Global Branch Predictor
* 用 4-bit 的 Global History Register
* 有多張 Pattern History Table（都是 2-bit counter），**用分支位址的低位元來決定該用哪一張 PHT**
* **Pentium Pro 是業界第一台廣受商業成功的 Out-of-order 執行機器**：結合了 Out-of-order + Superscalar + 兩層式分支預測 + 用 ROB 支援的 Precise Exceptions

#### 進一步改良：Gshare Predictor
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/326f5660-a4f0-41c6-9fbe-fa51fe51e90b" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9a4a9223-acae-4ea7-ad3e-1e70da4e3109" />


* **想法**：在索引 PHT 之前，把 GHR 的值跟分支的 PC 先做 **XOR**，藉此加入「這是哪一個分支」的額外上下文資訊
* **優點**：讓 PHT 的利用率更好、能同時考慮歷史與分支本身的差異
* **缺點**：增加存取延遲
* 參考文獻：McFarling, *Combining Branch Predictors*, DEC WRL Tech Report, 1993

---

### Local Branch Correlation（區域分支相關性）

#### 動機
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/679aeb82-5c79-477e-9f78-81bbc76166f7" />


* 想要「完美」地預測一個迴圈分支，關鍵在於**準確抓出迴圈的最後一次迭代**（因為那一次的結果會跟其他迭代不一樣）
* 如果能針對「每一種不同的區域歷史模式」各自維護一個獨立的 PHT entry，就能分辨出「現在是迴圈的第幾次迭代」——這招對「短」迴圈特別有效
* 小總結：Local History 將單一分支自身的歷史序列當作「迴圈進度條」，藉由識別最後一次迭代特有的 Pattern 來達成完美的邊界預測。

#### 怎麼實際捕捉這個相關性
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a5b78a03-ab72-43bf-adfe-f6679cad7537" />


* **想法**：每個分支各自維護一份「屬於自己」的歷史暫存器（而不是像 global 那樣全部分支共用一份）
* 根據「上次遇到同樣的區域歷史時，這個分支走的方向」來做預測
* 稱為 **Local History/Branch Predictor**，一樣是兩層：第一層是每個分支各自的歷史暫存器，第二層是「在那個區域歷史值底下」記錄的結果

#### Two-Level Local Branch Prediction 的具體結構
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/24f6b776-e661-4d7a-bd96-93d45e79a0af" />


* **第一層**：一組 Local History Register（每個 N bits），依分支的 PC 選擇要用哪一個區域歷史暫存器
* **第二層**：跟 global 版本一樣，用這個區域歷史值去索引一張飽和計數器表（PHT）
* 「不同的迴圈模式/階段」在硬體中就是透過被拆分成「PHT 表格中獨立的 Entry（格子）」來各自獨立預測與學習（不同的迴圈模式會個別在獨立一個區塊內，分別去做預測）

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c92c774b-8c1b-43c1-8190-965c4771ec76" />


---

### 補充：Two-Level Predictor 的分類法（Taxonomy）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/37925d22-2d3b-46f7-8f5c-aeef4801874d" />


Two-level predictor 可以用三個維度來分類：

* **BHR（Branch History Register）** 可以是：Global（G，全部分支共用）、per-Set（S，一群分支共用）、per-branch（P，每個分支各自獨立）
* **PHT 裡的計數器** 可以是：Adaptive（A，會動態更新）或 Static（S，固定不變）
* **PHT 本身** 可以是：Global（g）、per-Set（s）、per-branch（p）

> 這代表了一整個設計空間，前面介紹的 global predictor 跟 local predictor，其實只是這個設計空間裡的兩個特例。

---

### Hybrid Branch Predictor（混合式分支預測器）

#### 動機
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/77751841-da62-4321-8b49-4ca8d06d30d5" />


* 不同分支的「可預測性」本質上就不一樣：
  * 有些分支用 local history 預測比較準
  * 有些分支用 global history 預測比較準
  * 有些分支只需要簡單的 2-bit counter 就夠了
  * 甚至有些分支只需要 1 個 bit 就夠了
* **結論**：分支的可預測行為存在異質性（heterogeneity），沒有一套演算法可以通吃所有分支

#### 做法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c34ed298-d26b-4416-97e8-b40d2f76043d" />


* 同時使用多種預測演算法，再挑選「最好」的那個預測結果
* 例如：結合 2-bit counter 跟 global predictor

#### 優缺點

**優點**

* 準確率更好：不同預測器各自擅長不同的分支
* 減少熱身時間（warmup time）：先用「熱身快」的預測器頂著用，等「熱身慢但更準」的預測器真正熱身完成後再切換過去

**缺點**

* 需要額外的「meta-predictor」或「selector（選擇器）」來決定該用哪個預測器的結果
* 存取延遲更長
* 更多硬體與複雜度

> 參考文獻：McFarling, *Combining Branch Predictors*, DEC WRL Tech Report, 1993

#### 真實案例：Alpha 21264 的 Tournament Predictor
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2b420f1f-00a9-4c3b-9a51-6868d572ee7d" />


* 最小分支懲罰：7 cycles；一般典型分支懲罰：11+ cycles
* I-cache 裡存了 48K bits 的目標位址
* 預測器表格在 context switch（切換行程）時會被重置

---

### 補充議題：Biased Branches 與 Branch Filtering
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4255b33c-00e5-484e-b0e3-7c3b25798215" />


* **觀察**：很多分支其實是「偏向某一邊」的（例如 99% 的時候都是 taken）
* **問題**：這些偏向型分支會「污染」分支預測結構——它們會在分支預測表跟歷史暫存器裡造成「干擾（interference）」，反而讓其他分支變得更難預測
* **解法**：偵測出這些偏向型分支，改用更簡單的預測器來處理它們（例如 last-time predictor 或靜態預測），把複雜、昂貴的預測資源留給真正需要的分支
* 參考文獻：Chang et al., *Branch classification: a new mechanism for improving branch predictor performance*, MICRO 1994

---

### 分支預測做到這樣，夠了嗎？
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/476fdc48-10fd-4f37-9f06-218b886e5816" />


* Hybrid branch predictor 普遍能做到 **90% ~ 97%** 的平均預測準確率
* 但有些「困難」的 workload 仍然表現很差：
  * 例如 `gcc`：用 tournament prediction 最高只能做到 IPC = 9，但如果有完美預測，理論上可以做到 IPC = 35
  * **差距非常巨大**，說明分支預測仍然有很大的進步空間

---

### 其他類型的分支預測器
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/07c9f86a-9076-4b00-92ad-5fb9466f85f0" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/48f5e378-3521-4dd8-af87-f1501d2acac2" />


* **Loop Branch Detector/Predictor（迴圈分支偵測/預測器）**
  * 偵測並預測迴圈的迭代次數
  * 對迭代次數少、且次數本身具有可預測性的迴圈效果很好
  * 實際用在 Intel Pentium M 裡（搭配 Jump Predictor）
* **Perceptron Branch Predictor（感知器分支預測器）**
  * 學習「各個分支之間」的方向相關性
  * 用簡單的機器學習方式，給每個相關性分配一個權重
  * 參考文獻：Jimenez and Lin, *Dynamic Branch Prediction with Perceptrons*, HPCA 2001
* **Hybrid History-Length Based Predictor（混合歷史長度預測器，即 TAGE 系列）**
  * 用多張、各自使用不同歷史長度的表
  * 參考文獻：Seznec, *Analysis of the O-Geometric History Length Branch Predictor*, ISCA 2005

---

### Perceptron Branch Predictor 細節

#### 背景概念：什麼是 Perceptron（感知器）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/77c1d19c-8e79-4e79-90be-1f8f0ec1f219" />


* 感知器是生物神經元的簡化模型，也是一種簡單的二元分類器
* 把輸入向量 `X` 映射成 0 或 1 的輸出
* 感知器會學習一個線性函數：每個輸入元素如何影響輸出（這些「如何影響」的程度存放在內部的權重向量 `Weight` 裡）
* 輸出規則：`Weight . X + Bias > 0`

#### 套用到分支預測的情境
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/16b2c1ff-b08f-41fc-a04a-36fe01ce4b4a" />


* 輸入向量 `X`：分支歷史暫存器（GHR）裡的每一個 bit
* 輸出：對目前這個分支的預測結果

#### 運作細節
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8d77c7fd-92cf-4c6e-a208-19c550084478" />


* 每個分支各自對應一個 perceptron
* Perceptron 內部有一組權重 `wi`，每個權重對應 GHR 裡的一個 bit
  * 權重代表「這個歷史 bit」跟「這個分支方向」的相關程度
  * 正相關 → 很大的正權重；負相關 → 很大的負權重
* **預測方式**：
  * 把 GHR 的每個 bit 表示成 `1`（代表 taken）或 `-1`（代表 not-taken）
  * 計算 GHR 向量跟權重向量的「內積（dot product）」，再加上一個獨立於歷史的 bias 權重（代表這個分支本身的偏向）
  * 如果內積結果大於 0，就預測 taken
* **訓練方式**：根據真正的分支結果，去調整內部的權重，讓下次預測更準

#### 優缺點
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b929ea57-77f9-4a9a-8bbe-737334ca5d3c" />


**優點**

* 更精巧的學習機制，準確率更高
* 能夠支援比較長的分支歷史長度，進一步提升準確率

**缺點**

* 複雜度較高（需要加法樹來計算 perceptron 的輸出）
* **只能學習線性可分（linearly-separable）的函數**：例如沒辦法學會「兩個歷史 bit 之間的 XOR 型相關性」這種非線性關係

> Perceptron 是機器學習成功應用在處理器設計上的一個代表性案例，實際用在 AMD Piledriver / Zen / Zen2 等處理器裡。
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/261fc176-132d-4c4b-a31e-b7ce05ebd792" />


---

### TAGE Branch Predictor（另一個進階方向）

#### 核心想法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8d29d599-dab1-45b5-88a5-af5b806f327f" />


* **觀察**：不同的分支，需要「不同長度」的歷史才能被準確預測
* **想法**：準備多張 PHT，分別用「不同歷史長度」的 GHR 去索引，再智慧地把不同的 PHT entry 分配給不同的分支使用

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4dcfc0d5-86ae-4d87-ad4f-3f1e884466ab" />


#### 優缺點
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ed82eeda-1f19-4b93-9cfc-64461df48768" />


**優點**

* 能針對每個分支選擇「最適合」的歷史長度，準確率更好
* 能支援很長的分支歷史長度，進一步提升準確率

**缺點**

* 硬體（設計）複雜度不低
* 需要精心挑選 hash 函數與表格大小，才能同時兼顧準確率與存取延遲

> TAGE 是近年來相當成功、被許多現代處理器實際採用的設計方向。

#### 真實案例：AMD Zen2 的多層式分支預測器
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c329b1b8-0f1a-4e1d-979e-01316b514e78" />


* 採用「Perceptron（第一層）+ TAGE（第二層）」的多層式分支預測架構

---

### 補充：全域分支相關性的實際研究結果
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3b333377-e536-4caa-a5b8-81dcd3466463" />


* 針對「X 是否相關於 Y、Z 這兩個先前分支」的研究發現：**實際上往往只有最近的 3 個分支方向，才真正對預測有顯著幫助**
* 參考文獻：Evers et al., *An Analysis of Correlation and Predictability: What Makes Two-Level Branch Predictors Work*, ISCA 1998

---

### 分支預測的最新發展（State of the Art）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4d55b605-44ae-44d1-b1b8-0de8067d8e44" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/387c9baa-a74f-4064-b578-60db940ddbef" />


* 這是一個仍在積極研究中的領域，有專門的 **Branch Prediction Championship（CBP）** 競賽持續在尋找更準確的預測演算法
* 目前的業界標竿是 **TAGE-SC-L**（Seznec, CBP 2014）
* **近期研究方向**：用卷積神經網路（Convolutional Neural Network）處理「難以預測」的分支
  * 動機：要在「很長、很雜訊」的全域歷史裡找出隱藏的相關性很困難
  * **BranchNet**：CNN 預測器專門處理難預測的分支，搭配 TAGE-SC-L 處理其餘的一般分支（Zangeneh et al., MICRO 2020）

---

### Branch Confidence Estimation（分支預測信心度估計）

#### 核心想法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/749a9290-1352-41c1-9aed-e900dfeb3113" />


* 不只是做出預測，還要**估計這次的預測有多大機會是正確的（信心度）**

#### 為什麼需要信心度？

可以用來決定該怎麼做投機（speculation），例如：

* 該選用哪一個 predictor / PHT / table
* 要不要繼續沿著目前猜測的路徑 fetch 下去
* 要不要改用別的方式處理這條分支，例如切換成 **Dual-path Execution（雙路徑投機執行）** 或 **Predicated Execution（條件式執行）**

#### 怎麼估計信心度
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4e6ccd47-0483-432e-84eb-823a446fe9b1" />


* 範例做法：記錄這個分支過去 N 次「預測對/錯」的紀錄，根據這個對/錯模式，去猜這一次的預測大概會不會準

#### 信心度估計的實際應用：Pipeline Gating
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ec72fa3d-fb42-473a-93dc-a902ebedfdfb" />


* 如果信心度很低（代表很可能猜錯），可以選擇性地「關閉」繼續投機 fetch 的動作，藉此省下白做工的能源消耗
* 參考文獻：Manne et al., *Pipeline Gating: Speculation Control for Energy Reduction*, ISCA 1998

---

### 分支預測研究還沒結束
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2a8fc9dd-8d57-4a6c-a5f2-a8e7f03492e7" />


* 這個領域目前仍然有研究社群持續在努力：持續尋找比目前最先進方案誤判率更低的分支方向預測器
* 投影片附上 2025 年 CBP 競賽資訊（提交截止日 2025 年 5 月 2 日），代表這是一個至今（也就是這堂課開課的當下）仍然活躍的研究主題

---

### 回到大架構：分支處理的六種方法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/42913580-bd47-4486-9984-bca7048b2a7b" />


課程最後把視角拉回到最初列出的六種處理控制相依的方法：

1. Stall（停頓）
2. **Branch Prediction（分支預測）**——這兩堂課的重點主題，已完整涵蓋
3. Delayed Branching（延遲分支）
4. Fine-grained Multithreading（細粒度多執行緒）
5. Predicated Execution（條件式執行）
6. Multipath Execution（多路徑執行）

---


[回目錄](#toc)

---
<a id="m10d14"></a>

## 2026 年 10 月 14 日

## 今日進度：

### 資料：複習7/3 - 10/7 內容


[回目錄](#toc)

---
---
<a id="m10d19"></a>

## 2026 年 10 月 19 日

## 今日進度：

### 資料：複習7/3 - 10/14 內容


[回目錄](#toc)

---
<a id="m10d20"></a>

## 2026 年 10 月 20 日

## 今日進度：

### 刷題：複習 HDLBits 7/3 - 10/19 進度


[回目錄](#toc)

---
<a id="m10d27"></a>

## 2026 年 10 月 27 日

## 今日進度：

### 資料：複習7/3 - 10/20 內容


[回目錄](#toc)

---
<a id="m11d17"></a>

## 2026 年 11 月 17 日

## 今日進度：
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L17](https://www.youtube.com/watch?v=QvT_9vznrpg&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=21)


## 關鍵知識/詞彙：

### 複習：Superscalar 與它的限制
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/aecf88e8-3200-4e6e-b6b2-cee79a488edb" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7ca819b1-7ed2-4748-a0f5-c4a17c970ef4" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d98f9903-d000-4375-8903-4872ed9059da" />


* Superscalar：一個 cycle 內 fetch、decode、execute、retire 多條指令（N-wide 代表每 cycle N 條）
* 需要多份 datapath 資源，而且**硬體要對同時 fetch 進來的指令做相依性檢查**
* 沒有相依時（例如 `lw / add / sub / and / or / sw` 六條互相獨立的指令）：理想 IPC = 2，實際 6 條指令 3 個 cycle 發射完，IPC = 2
* 有相依時（後面的指令要用前面指令的結果）：理想 IPC 仍是 2，但因為 stall，6 條指令花了 5 個 cycle，**實際 IPC = 1.2**
* 投影片的思考題：能不能重新排序這些指令讓 IPC 回到 2？這個「重新排序」正是 VLIW 要交給編譯器做的事

---

### VLIW 的核心概念

#### 與 Superscalar 的分工差異
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/73144a39-5315-4b40-9370-24b7cbfaf9bc" />


| | Superscalar | VLIW |
|---|---|---|
| 誰找出獨立指令 | 硬體在執行期間 fetch 多條指令後做相依性檢查 | **軟體（編譯器）** 在編譯期把互相獨立的指令打包 |
| 一次 fetch 的單位 | 多條一般指令 | 一個「指令 bundle（很長的指令字）」 |
| 硬體相依性檢查 | 需要 | **不需要** |
| 硬體複雜度 | 高 | 低（Simple hardware, complex compiler） |

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1d12cef3-2d75-4058-8417-72529f333938" />


* 一個 very long instruction word 由多條**彼此獨立**的指令組成，由編譯器靜態排程（static scheduling）打包
* 打包在同一個 bundle 裡的指令在邏輯上可以完全無關（這點跟之後會學的 SIMD / Vector 處理器不同）
* 歷史源頭：Fisher, *Very Long Instruction Word architectures and the ELI-512*, ISCA 1983（ELI = Enormously longword instructions，512 bits）

#### 傳統 VLIW 的三個特徵
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a1a3296f-25eb-42d4-a233-ccc468c8cb56" />


1. 多個 functional unit，一次 fetch 並執行多條指令
2. 同一個 bundle 裡的指令以 **lock step（同步鎖步）** 方式執行
3. bundle 裡的指令在位置上就被靜態對齊好，可直接送進對應的 functional unit

#### VLIW 效能範例（2-wide bundle）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3d69224b-b878-4702-be9b-b0ba2bd457d5" />


* 編譯器把六條指令排成三個 bundle：`(lw, add)`、`(sub, and)`、`(or, sw)`
* 因為每個 bundle 裡的兩條指令保證獨立，**6 條指令 3 個 cycle 發射完，IPC = 2**
* 重點：這個結果是由編譯器的排程保證的，硬體完全沒有做相依性檢查

---

### Lock-Step 執行
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b7239ff1-b503-48f6-bfb4-b6b777c59f5c" />



* **All or none**：bundle 裡只要有一個運算 stall，同一個 bundle 的所有運算都要跟著 stall
* 在「真正的 VLIW」機器裡：
  * 編譯器負責處理所有跟相依有關的 stall
  * 硬體不做相依性檢查
* 投影片留下的問題：**可變延遲的運算（如 cache miss 的記憶體存取）怎麼辦？** 編譯器在編譯期無法預先得知，這是 VLIW 的根本弱點之一

---

### VLIW 的設計哲學：聰明的編譯器、笨的機器
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/76513270-cce0-4188-bc01-6e87d6b8f8df" />


* 論文標題就是這個精神：Fisher et al., *Parallel Processing: A Smart Compiler and a Dumb Machine*, 1984
* 類比 RISC：
  * RISC（John Cocke 等人，1970 年代，IBM 801）：編譯器負責把高階語言翻成簡單指令並重排以求高效能，硬體只做很少的翻譯與解碼
  * VLIW（Josh Fisher，ISCA 1983）：編譯器負責找出 ILP，硬體盡可能簡單，每個 bundle 以 lock step 執行
* 好處：硬體簡單，所以頻率較高、容易設計、功耗低

---

### 商用 VLIW 機器
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/63e4c3e1-eac3-47d1-b656-f10d66d50c6d" />


* Multiflow TRACE（Josh Fisher，7-wide、28-wide）
* Cydrome Cydra 5（Bob Rau）
* **Transmeta Crusoe**：把 x86 二進位碼翻譯成內部的 VLIW 指令
* TI C6000、Trimedia、STMicro（DSP 與嵌入式處理器）以及部分 ATI/AMD GPU：**商業上最成功的 VLIW 應用**
* **Intel IA-64**：不是完全的 VLIW，但建立在 VLIW 原則上，稱為 **EPIC（Explicitly Parallel Instruction Computing）**
  * bundle 裡可以有彼此相依的指令
  * 指令格式中用少數幾個 bit 明確指出 bundle 裡哪些指令相依於哪些指令

---

### VLIW 的優缺點
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5eb382c2-3837-4c85-b34e-976f1bf3012a" />


**優點**

* 不需要動態排程硬體，硬體簡單
* bundle 內不需要相依性檢查，所以多指令發射的硬體簡單，也不需要 renaming
* fetch 之後不需要做指令對齊 / 分派到不同 functional unit 的動作

**缺點**

* 編譯器必須每個 cycle 找出 N 條獨立運算；找不到時就要在 bundle 裡塞 **NOP**，造成**並行度損失與程式碼變大**
* 當執行寬度 N、指令延遲、functional unit 組成改變時，**必須重新編譯**（Superscalar 則不需要）
* Lock-step 讓彼此獨立的運算也跟著 stall：最長延遲的那條指令完成前，bundle 內沒有任何指令能前進

#### VLIW 小結
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/13b11c40-62c1-4d9e-9a4e-2df923a3e72c" />


* VLIW 簡化硬體，但需要複雜的編譯技術
* 純編譯器方案的下行風險：
  * 無法容忍可變或長延遲運算（lock step）
  * NOP 太多（沒找到足夠並行度）
  * 靜態排程和 microarchitecture 綁得很緊：為某一代最佳化的程式碼，在下一代上可能表現很差
* 正面意義：
  * 為 VLIW 發展出的大部分編譯器最佳化，也被用在一般最佳化編譯器（包含 Superscalar 的編譯）
  * 當並行度比較容易被編譯器找到時，VLIW 非常成功（傳統上是嵌入式、DSP、GPU）

---

### 編譯器端的代表性技術

#### **Trace Scheduling**（Fisher, ELI-512 論文）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8f74432a-b1cf-4b1b-9188-ea5104ba860c" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/45a2b4a2-d4b9-4d90-99aa-38bc98c5c675" />


#### **Basic Block Reordering**：
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9ce1b5a0-513c-4da6-a7f3-d80e6c35520c" />


  * likely-taken 分支會傷害 "always not taken" 預測的準確度，也讓靜態重排困難
  * 做法：根據 profiling 重排 basic block，把 likely-taken 轉成 likely-not-taken
  * Basic block：單一入口、單一出口的程式碼
  * 例：控制流圖中 A 後面 99% 走 B、1% 走 C，Layout 1（A, B, D, C）的分支預測錯誤最少（Pettis & Hansen, PLDI 1990）
    
#### **Superblock**：
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/41f2bc97-28a1-4140-a2fd-0d2d8357a69e" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/50851693-a5a9-4e8a-9729-04874c30149f" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8b8aa2f7-4a8a-431f-8ade-1976d9f8195b" />


  * 想法：把頻繁執行的 basic block 合併成「**單一入口、多個出口**」的較大區塊，大致會被當作直線程式碼執行
  * 優點：減少分支預測錯誤；讓編譯器能在 superblock 內做更積極的最佳化與重排
  * 缺點：程式碼變大、需要重新編譯、依賴 profile
  * 形成方式：先找出一條 trace，再用 **tail duplication**（把 side entrance 之後的 basic block 複製一份，消除 side entrance）把 trace 轉成 superblock
  * 範例：在 superblock 內，原本 `opC: mul r3 <- r2, 3` 在複製出 `opC'` 後，可以做 common subexpression elimination，把第二次乘法改成 `mov`（Hwu et al., 1993）
    
#### 其他列名：IMPACT（Chang et al., ISCA 1991）、Hyperblock（Mahlke et al., MICRO 1992，用於 predicated execution）、Bulldog VLIW 編譯器（John Ellis, 1984）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5caad783-4bf7-4d7b-b990-671b72056927" />

---

### ISA 翻譯（ISA Translation）

#### 想法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/df6076ba-89a7-4237-a116-9af91c2086c5" />


* 可以把程式設計師看到的 ISA（virtual ISA）翻譯成另一個內部的 implementation ISA，藉此取得更好的取捨
* 常見方向：Complex（CISC）轉 Simple（RISC）、Scalar ISA 轉 VLIW ISA

#### 真實案例
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1cc7907a-7512-4fa7-983b-220569f5d2b8" />


* **Intel / AMD x86**：在硬體中把 x86 指令翻成程式設計師看不到的 micro-operations
* **Transmeta**：用軟體（code morphing software）把 x86 翻成「秘密的」專屬 VLIW 指令
* **Apple Rosetta 2**：二進位轉譯器（用於 Apple M1，2021）
* **NVIDIA Denver**：ARM 處理器，搭配動態程式碼最佳化（Dynamic Code Optimization, DCO）
  * 硬體解碼器會週期性地 profile 最近 taken 的分支，把分支歷史放進共享 buffer
  * DCO 系統發現夠熱的程式碼後，把輸入的 ARM 程式碼最佳化成 microcode 執行區域
  * 軟硬體共同設計的好處之一：DCO 軟體可以在現場升級，用來修正功能、效能或安全問題

#### 與 Semantic Gap 的關係
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/332c0aa7-1ea8-4f77-8dc5-6137c9a7471d" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/94f5eac2-ef74-45d1-b014-968c90366a5d" />


* Semantic gap：指令、資料型態、定址模式離高階語言（HLL）有多近
  * 小 semantic gap（複雜指令的 ISA）：HLL 較容易映射到 ISA，軟體設計者工作較少、硬體設計者工作較多，最佳化負擔在硬體
  * 大 semantic gap（簡單指令的 ISA）：映射較難，軟體工作較多、硬體工作較少，最佳化負擔在軟體
* 透過軟體或硬體的翻譯器，把 ISA 轉成不同的 implementation ISA，就能改變這個取捨；軟體、翻譯器、硬體三者都可以做運算重排

---

### 其他

* 投影片後段列出的是補充影片連結（Static Instruction Scheduling、ISA Tradeoffs 等往年課程），不是新的內容
* Backup Slides（Fast & Wide Fetch、Trace Cache、Delayed Branching 等）標示為補充，課堂沒有講，這份筆記沒有展開

---

### 通用系統 vs 專用系統
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/03a74d19-1476-46cd-ae5b-dd1fe4b84d09" />

| | General Purpose（CPU、GPU、FPGA） | Special Purpose（ASIC） |
|---|---|---|
| 特性 | 彈性高，可執行任何程式，容易程式設計與使用 | 效率與效能高 |
| 缺點 | 效能與效率不是最佳 | （通常）難以程式設計與使用，不彈性，只能跑有限的程式 |
| 範例 | Apple M1、Nvidia GTX 1070、Xilinx Spartan | Cerebras WSE-2 |

Systolic Array 屬於「專用加速器」這一端。

---

### Systolic Array 是什麼
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/163a7fea-d88c-4538-a5b7-3631c0ee0fb8" />

* 是一種**執行模型（execution model）**，實作「systolic computation」，**不同於 von Neumann，也不同於 dataflow**
* 最初設計為專用加速器，用於：convolution、filtering、pattern matching、影像與視覺處理中特定的矩陣/向量運算、訊號處理、pattern recognition 等
* 目前大量用在機器學習（專用的 ML 加速器）
* 這個通用的執行模型可以被推廣（課程後面會看到）

#### 動機與目標
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1a3d5a7d-5465-4036-8926-1aa323f242de" />


要設計的加速器需要：

* 簡單、規則的設計（獨特元件的種類要少而規則）
* 高並行度，帶來高效能
* **運算與 I/O（記憶體）頻寬的平衡**

#### 核心想法

* 把**單一個處理單元（PE，Processing Element）換成一整個規則排列的 PE 陣列**，並仔細安排資料在 PE 之間流動的方式，讓它們共同把一份輸入資料轉換完，再輸出回記憶體
* 好處：**對每一筆從記憶體取出的資料，盡可能做最多的運算**

#### 心臟與血液的比喻（Kung, 1982）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3174b5cb-da6c-4fe1-ae05-b0c1a686412c" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6753c666-900e-49c6-8193-cc9c9e6db1ec" />


| 比喻 | 對應 |
|---|---|
| 心臟 | Memory |
| 血液 | Data |
| 細胞 | PE |

* Memory 像心臟一樣以有節奏的方式把資料「推」過許多 PE，資料在回到記憶體之前會經過很多處理單元
* 像血液流動：心臟 → 許多細胞 → 心臟；不同細胞各自「處理」血液，很多血管同時運作，可以是多維的

#### 與 Pipelining 的差異
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/39443a5f-f223-416f-baaa-c153418cc179" />


* 這裡的單位是獨立的 PE
* 陣列結構可以是非線性、多維的
* PE 之間的連線可以是多方向的（速度也可以不同）
* PE 可以有本地記憶體，並執行 kernel（而不是一條指令的某個階段）

---

### 背景：卷積（Convolution）與 CNN
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c1c02fee-b636-4fa9-9668-47dd44e2a8e1" />


Systolic array 的經典範例是 convolution，用於 filtering、pattern matching、correlation、polynomial evaluation 與許多影像處理；在機器學習裡，CNN 可以有上百層卷積層。

#### 2D Convolution 範例
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/443751f8-5717-46b0-92ad-9ddeccb55b9d" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8fdf33a1-9217-467d-bff7-14a58d0d9ff6" />


* 輸入 5x5，kernel（filter）3x3，stride 1，padding 1，輸出 5x5
* 輸出尺寸公式：`Output Dim = (Input + 2*Padding - Kernel) / Stride + 1`
  * 代入：`(5 + 2*1 - 3) / 1 + 1 = 5`
* 卷積層可以用**矩陣乘法**實作：把輸入特徵 unroll 成矩陣 X，濾波器排成矩陣 W，輸出特徵 Y 就是矩陣相乘的結果

#### CNN 發展脈絡（投影片列舉）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/bfc69250-e12e-4300-bd1c-3fbe33801a15" />


* LeNet-5：手寫數字辨識的 CNN
* AlexNet（2012）：贏得 ImageNet 分類競賽，準確率比當時最佳高出約 10 個百分點
* GoogLeNet（2014）：層數從 AlexNet 的 8 層增加到 22 層
* ResNet（2015）：投影片以人類錯誤率 5.1% 作為對照基準
* 小故事：ImageNet 獲勝的 Deep CNN 的 GPU 實作，出自修了 Hwu 的 Programming Massively Parallel Processors 課程的學生

---

### Systolic 卷積範例（1D）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c57c9450-252b-4201-8b61-69305df6da4c" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a6fa0491-4c63-4a74-b42d-5593448d9f6c" />



* 目標：計算

```
y1 = w1*x1 + w2*x2 + w3*x3
y2 = w1*x2 + w2*x3 + w3*x4
y3 = w1*x3 + w2*x4 + w3*x5
```

* 從投影片的圖來看這個設計：
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/00b097c3-0827-42a5-9be6-28dc032f8670" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7a3c73cd-4120-479e-81a6-8f2b50c09bad" />



* 每個 PE 內固定放一個權重（`w1`、`w2`、`w3`）
* 輸入 `x` 從一側依序流進陣列，經過 latch 一格一格往前傳
* 部分和 `y` 沿著另一個方向流動，每經過一個 PE 就加上 `w * x` 的乘積
* 值得把**加法器與乘法器分開實作**，讓加法與乘法的執行可以互相重疊（overlap）
* 要**仔細安排資料何時送進陣列、輸出何時被緩衝**；當陣列維度增加，或 PE 的延遲比較不可預測時，這件事會更複雜

---

### 2D Systolic Array：矩陣乘法範例
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/75c69830-6b02-4a4c-80cf-dd4393302c34" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/48b7e1de-beab-4330-a112-daaaaf515e02" />



* 目標：計算兩個 3x3 矩陣相乘 `C = A x B`，**最終結果留在各個 PE 的累加器（accumulator）裡**
* 每個 PE 有輸入 `M`（從左）、`N`（從上），輸出 `P`（往右）、`Q`（往下），內部有累加暫存器 `R`
* PE 的動作：

```
P = M
Q = N
R = R + M * N
```

* 做法：A 的列從左邊送進、B 的行從上方送進，兩邊的資料在時間上呈現斜向錯開（補 0 對齊），資料在 PE 之間一格一格傳遞；每個 PE 在對應的時刻剛好收到需要相乘的 `a` 與 `b`，乘完累加進 `R`
* 這個例子具體展示了「資料有節奏地流過陣列、每筆資料被多個 PE 重複使用」的概念

#### 組合與串接
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/62830b84-7ef7-4ca8-aaf9-62e795b101f1" />


* Systolic array 可以串接起來形成更強的系統
* 投影片範例：一個可以即時對「到目前為止到達的所有資料」做最小平方擬合（least-squares fit）的 systolic 系統

---

### Systolic Array 的優缺點
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0b03ed0d-7333-4983-9f04-4debe4891dd6" />


#### **優點**

* 有原則：有效利用有限的記憶體頻寬，讓運算與 I/O 頻寬取得平衡
* 專用化（運算要符合 PE 的組織與功能）帶來：效率提升、設計簡單、高並行度與高效能
* 用比較少的記憶體頻寬需求完成更多事

#### **缺點**

* 專用化的代價：**不具通用性**，因為運算必須符合 PE 的功能與組織

---

### 讓 Systolic Array 更有可程式性
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/540c9787-6f45-4381-9be6-49c1f73807d4" />


* 每個 PE 可以儲存**多個權重**，並可在執行中動態切換（方便實作 adaptive filtering 等）
* 更進一步：每個 PE 擁有自己的資料記憶體與指令記憶體
  * 資料記憶體用來存部分/暫存結果與常數
  * 這會走向 **stream processing、pipeline parallelism**，更一般來說就是 **staged execution（分階段執行）**

#### Pipeline-Parallel（管線化）程式
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/71a0ee9e-e93b-46d2-a24d-3ecbe109d7d2" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/97420a5e-26db-4ccf-b977-662fe4595c49" />


* 把迴圈的每次迭代切成若干「stage（階段）」的程式碼片段（例：`Compute1 -> A`、`Compute2 -> B`、`Compute3 -> C`）
* 不同的 thread 在不同的 core 上執行不同的 stage
* core 可以針對它所執行的運算做專用化
* 投影片以「Pipelined File Compression」作為範例，這是把 systolic 的概念推廣到多核心軟體管線的例子（參考：Suleman et al., *Data Marshaling for Multi-core Architectures*, ISCA 2010）

---

[回目錄](#toc)

---
<a id="m11d25"></a>

## 2026 年 11 月 25 日

## 今日進度：
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L18](https://www.youtube.com/watch?v=GhFI92OD-Fo&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=22)


## 關鍵知識/詞彙：

### Systolic Array 的優缺點
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c99aced8-a31c-411f-bf5d-598642c178ca" />


**優點**

* 專用化，效率高
* 每筆資料被重複使用多次，減少反覆從記憶體抓取，更有效利用記憶體頻寬
* 高並行度
* 資料流與控制流都很規則，容易實作

**缺點**

* 不擅長利用「不規則」的並行性
* 專用化，不具通用性；需要軟體與程式設計師支援才能更通用
* 如果問題不太符合陣列結構，很難寫程式

---

### Systolic Array 實例
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ecc8e255-78af-4c93-b795-2b2251f6a0c0" />


### WARP Computer（H. T. Kung, CMU, 1984 - 1988）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d66053ee-c478-4b2f-b724-1ed887b0eca3" />


* 10 個 cell 組成的線性陣列，每個 cell 是 10 Mflop 的可程式處理器
* 接在一台通用 host 機器上
* 用高階語言加最佳化編譯器來寫程式
* 大量用於加速視覺與機器人任務
* 參考：Annaratone et al., *Warp Architecture and Implementation*, ISCA 1986

#### Google TPU（現代 systolic array 的代表）

**TPU v1（Jouppi et al., ISCA 2017）**

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0bd11491-748f-4866-82ed-2182427f7beb" />


* 以 PCIe 卡的形式插在伺服器裡
* 核心是 Matrix Multiply Unit：資料從一側流入，partial sum 沿著陣列流動，最後進入 256 個 accumulator RAM（回顧：這就是 17b 的 2D systolic 矩陣乘法，結果留在累加器）

**各世代差異（投影片列舉的數字）**

| 世代 | 重點變化 |
|---|---|
| TPU v1 | 1 顆晶片，DDR3，整數/定點運算（23 TOPS），只做 inference |
| TPU v2 | 4 顆晶片，High Bandwidth Memory，浮點運算，每顆 45 TFLOPS，可做 training 與 inference |
| TPU v3 | 每顆 32GB HBM（v2 為 16GB），4 個 Matrix Unit（v2 為 2 個），每顆 90 TFLOPS |
| TPU v4 | 2021 年每顆 250 TFLOPS，每個 board 1 ExaFLOPS；新增應用包括電腦視覺、NLP、推薦系統、下圍棋的強化學習 |

* 另有整理三代 TPU 設計經驗的論文、TPUv4 的近期論文，以及 Google Edge TPU 的分析（Boroumand et al., PACT 2021）

#### 資料搬移的能耗
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3c733361-5fa9-4650-bacb-d154d8672225" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d5e7d310-025f-43de-902b-229b65c78752" />


* 在大型 ML 模型中，系統總能耗超過 90% 花在記憶體
* 對 Google 使用的 LSTM 與 Transducer 模型，超過 90% 的能耗花在 off-chip interconnect 與 DRAM
* 這個結論呼應 systolic array 的核心訴求：讓每筆資料被多次使用，減少資料搬移

#### 其他 ML 加速器
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e1a4d09e-a619-4f21-b763-d3e20a01b559" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8701a317-a945-4345-a0af-8a3b77caabb7" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/33c0bdc4-fcc8-4e14-bcc5-318c32c15810" />


* **Cerebras Wafer Scale Engine**：整片晶圓做成一顆晶片

| 世代 | 核心數 | 電晶體數 | 面積 | 對照的最大 GPU |
|---|---|---|---|---|
| WSE（2019） | 400,000 | 1.2 兆 | 46,225 mm2 | NVIDIA TITAN V：211 億電晶體、815 mm2 |
| WSE-2（2021） | 850,000 | 2.6 兆 | 46,225 mm2 | NVIDIA Ampere GA100：542 億電晶體、826 mm2 |
| WSE-3（2023） | 投影片以 Hot Chips 2024 圖為主，無文字數據 | | | |

* **Microsoft Brainwave**：FPGA 加速（投影片只有圖，無文字說明）

---

### Flynn's Taxonomy（Flynn 分類）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/71736308-9bc6-4fbc-b99a-166b2c50272c" />


Mike Flynn, *Very High-Speed Computing Systems*, Proc. of IEEE, 1966。依「指令流」與「資料流」的數量分四類：

| 類別 | 定義 | 代表形式 |
|---|---|---|
| SISD | 單一指令處理單一資料 | 一般純量處理器 |
| SIMD | 單一指令處理多筆資料 | Array processor、Vector processor |
| MISD | 多個指令處理單一資料 | 最接近的是 systolic array processor、streaming processor |
| MIMD | 多個指令處理多筆資料（多個指令流） | Multiprocessor、Multithreaded processor |

* Flynn 論文中的 MISD 範例，類似「廣義的 systolic array」
* Flynn 論文中的 SIMD 範例，類似 array processor

---

### Data Parallelism 與 SIMD 的概念
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5516e659-4982-4225-8de0-7168d3a2d6c5" />


* **Data parallelism**：並行性來自「對不同資料做同一種運算」（例：兩個向量的 dot product）
* 對照：
  * Dataflow：並行性來自「用資料驅動方式平行執行不同運算」
  * Thread（控制）並行：並行性來自「平行執行不同的控制執行緒」
* SIMD 利用的是 operation-level parallelism：同一個運算同時作用在不同資料上，可視為 ILP 的一種，只是這些指令剛好相同

#### SIMD 處理範式
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9d5d74d8-f80b-41ed-9acf-4d060ca726dd" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a5b89553-e565-4046-8b09-30c51c0bc0d0" />


* 單一指令作用在多筆資料上，可以「在時間上」或「在空間上」展開
* 需要多個處理單元（PE，即 execution unit）
* **Time-space duality（時間與空間的對偶）**：
  * **Array processor**：一條指令在同一時間，用不同的空間（多個 PE）處理多筆資料
  * **Vector processor**：一條指令在連續的時間步驟，用同一個空間（同一個 PE）處理多筆資料

#### Array vs Vector Processor（以指令序列 LD、ADD、MUL、ST 為例）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ee01f4a6-5b63-475c-b10b-e32b55ab69f3" />


| | Array Processor | Vector Processor |
|---|---|---|
| 同一時間 | 多個 PE 做同一種運算（如 LD0 LD1 LD2 LD3 同時） | 不同的運算在不同時間點錯開，形成 pipeline |
| 空間 | 不同的運算在不同空間（不同列） | 同一種運算固定在同一個空間 |
| 直觀印象 | 橫向展開 | 縱向 pipeline |

#### SIMD Array Processing vs VLIW
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ea602288-4dee-4a03-93b1-a89c75eede0c" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/58045ee3-738d-4535-8058-e8e3a46b3d6a" />


* VLIW：把多個彼此**獨立的不同運算**打包成一條長指令
* Array processor：**單一運算**作用在多筆**不同的資料**上

#### 向量暫存器（Vector Registers）

* 每個 vector register 存 N 個 M-bit 的值，存的是整個向量而不是單一純量

---

### Vector Processors

#### 基本概念
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b67f3747-0166-4b8a-8173-23e7ddace65f" />


* 向量是一維的數字陣列，許多科學與商業程式都用得到：

```c
for (i = 0; i <= 49; i++)
    C[i] = (A[i] + B[i]) / 2;
```

* Vector processor 的指令是對向量運算，而不是對單一純量

#### 基本需求

1. **Vector registers**：載入與儲存向量
2. **Vector length register（VLEN）**：處理不同長度的向量
3. **Vector stride register（VSTR）**：向量元素在記憶體中可能不連續
   * Stride：記憶體中兩個相鄰向量元素之間的距離

#### Vector Stride 範例：矩陣乘法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/73f6e82a-b168-4f15-b166-c65abc5f38c9" />


* A 為 4x6、B 為 6x10，皆以 row-major 順序存在記憶體，C = A x B 為 4x10
* 載入 A 的一列（A0 到 A5）：位址每次加 1，**stride = 1**
* 載入 B 的一行（B0 到 B50）：位址每次加 10（跳過一整列），**stride = 10**

#### 向量指令的特性
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/84d4cbb0-a5c8-43be-9411-dde92ebcc571" />


* 一條向量指令在連續的 cycle 內對每個元素做運算
* 向量功能單元是 pipelined，每個 pipeline stage 處理不同的資料元素
* 向量指令可以讓 pipeline 更深：
  * 向量內部沒有相依性，所以向量內不需要硬體 interlock
  * 向量內沒有控制流
  * 已知 stride，容易計算所有元素的位址，因此容易載入甚至提早載入（prefetch）

#### 優點
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/07dc5b6b-c47d-49cc-92d7-4147a06497c0" />


* 向量內沒有相依性，pipelining 與平行化效果很好，可以用很深的 pipeline 又不付出深 pipeline 的代價
* 一條指令產生大量工作：降低 instruction fetch 頻寬需求，把 fetch 與控制開銷攤到很多資料上，**每個運算的能源效率高**
* 不需要明確寫迴圈，指令序列中的分支更少
* 記憶體存取模式高度規則

#### 缺點
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/871fb713-e45a-4200-9767-355a12fdd351" />


* 只有在並行性規則（資料/SIMD 並行）時才有用；並行性不規則時非常沒效率（例：在 linked list 中搜尋 key）
* 記憶體頻寬容易成為瓶頸，尤其是：
  1. 運算與記憶體操作的比例不平衡
  2. 資料沒有適當對應到記憶體 bank

---

### Amdahl's Law
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/812a53a2-f4e1-4f70-81ab-afb2185fa0c9" />


```
Speedup = 1 / ((1 - f) + f / N)
```

* `f`：程式中可平行化的比例
* `N`：處理器數量
* 最大加速比受「序列部分」限制，這是序列瓶頸（serial bottleneck）
* 所有平行機器都有這個序列瓶頸（參考：Amdahl, AFIPS 1967）

---

### Vector Processing 細節

#### Vector Registers 與控制暫存器
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4b8c2b74-b14d-4928-b022-0ecf697a212a" />


* 控制暫存器：**VLEN、VSTR、VMASK**
* 最大 VLEN 為 N，也就是一個 vector register 最多存放的元素數
* **VMASK（Vector Mask Register）**：標示向量中哪些元素要被運算，由向量測試指令設定，例如 `VMASK[i] = (Vk[i] == 0)`

#### Vector Functional Units
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/36d3822c-3f7f-4fa6-8b1e-5188520caf69" />


* 用深 pipeline 執行逐元素運算，所以時脈週期可以很快
* 因為向量元素彼此獨立，深 pipeline 的控制很簡單（例：六階段乘法 pipeline，`V1 * V2 -> V3`）

#### 歷史機器：CRAY
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d0294551-4057-4bda-b4a3-3ce443c7790f" />


* **CRAY-1**（Russell, CACM 1978）：
  * 有純量與向量兩種模式
  * 8 個 64 元素的向量暫存器，每個元素 64 bits
  * 16 個記憶體 bank
  * 8 個 64-bit 純量暫存器、8 個 24-bit 位址暫存器
* CRAY X-MP：投影片展示 ETH 校內收藏的 CRAY X-MP-28 與其系統架構、功能單元、配置圖
* Seymour Cray 名言：「如果你在犁田，你會選用兩頭強壯的牛，還是 1024 隻雞？」

---

### 向量記憶體系統

#### 問題與解法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/779cadfa-5fc8-4b47-8263-5b938f32b186" />


* 要載入/儲存多個元素；假設 stride = 1，如果能每 cycle 開始一個元素的載入，就能維持**每 cycle 一個元素**的吞吐量
* 問題：記憶體存取需要不只 1 個 cycle，怎麼辦？
* 解法：**Memory Banking**，把記憶體分成可獨立存取的 bank，把元素交錯（interleave）分散在各 bank

#### Memory Banking
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/90ddc32b-6e6d-45b1-bc6c-d97f12564c7a" />


* 記憶體分成多個可獨立存取的 bank，各 bank 共用位址與資料匯流排（減少晶片腳位）
* 每 cycle 可以開始並完成一次 bank 存取
* 只要 N 個存取都落在不同 bank，就能同時維持 N 個並行存取

#### Vector Memory System
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/95eabc5c-aaad-44f0-9dc1-728db7af9d7f" />


* 下一個位址 = 前一個位址 + Stride
* 如果同時滿足：stride = 1、連續元素交錯分佈於各 bank、**bank 數量 >= bank 延遲**，就能維持每 cycle 1 個元素的吞吐量

---

### 效能分析範例：Element-wise 平均
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4be31dbe-4c0c-4c5b-9d14-db70ef9222c6" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/72bd0030-ed6f-4387-b91f-18e9c9b6bd9c" />


```
For i = 0 to 49
    C[i] = (A[i] + B[i]) / 2
```

#### 純量程式碼

```
      MOVI R0 = 50                 1
      MOVA R1 = A                  1
      MOVA R2 = B                  1
      MOVA R3 = C                  1
  X:  LD   R4 = MEM[R1++]          11
      LD   R5 = MEM[R2++]          11
      ADD  R6 = R4 + R5            4
      SHFR R7 = R6 >> 1            1
      ST   MEM[R3++] = R7          11
      DECBNZ R0, X                 2
```

* 共 **304 個動態指令**
* In-order、1 個 bank：迴圈內前兩個 load 無法 pipeline（2 x 11 cycles），總計 `4 + 50 x 40 = 2004` cycles
* 若有 2 個記憶體埠，或 2 個 bank（B 與 C 存在不同 bank）：前兩個 load 可以 pipeline（1 + 11 cycles），總計 `4 + 50 x 30 = 1504` cycles

#### 向量程式碼（迴圈可向量化的條件：每次迭代彼此獨立）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7dc90504-0bcd-44c0-982a-c94c42540a85" />


```
MOVI VLEN = 50            1
MOVI VSTR = 1             1
VLD   V0 = A              11 + VLEN - 1
VLD   V1 = B              11 + VLEN - 1
VADD  V2 = V0 + V1        4  + VLEN - 1
VSHFR V3 = V2 >> 1        1  + VLEN - 1
VST   C = V3              11 + VLEN - 1
```

* 只有 **7 個動態指令**

#### 三種情境的 cycle 數比較
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/672da445-037f-4814-b1b4-246830b0aa51" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a526ee1c-3c42-4ca3-b8ca-10eba53837dc" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/64db6c9c-f7e2-4909-bfde-9b3f9d409e26" />


| 情境 | Cycle 數 | 說明 |
|---|---|---|
| 沒有 chaining，每個 bank 1 個埠 | **285** | 整個 vector register 必須完全 ready，後面的運算才能開始；用 16 個 bank（> 11 cycle 記憶體延遲）才能有足夠 bank 重疊存取來掩蓋延遲（前提：unit stride） |
| 有 chaining，每個 bank 1 個埠 | **182** | 兩個 VLD 無法 pipeline、VLD 與 VST 也無法 pipeline，因為每個 bank 只有單一埠（記憶體頻寬瓶頸） |
| chaining + 每個 bank 2 個 load 埠、1 個 store 埠 | **79** | 相較於純量 1504 cycles，約 **19 倍**的效能提升 |

#### Vector Chaining（向量串接）

* **Vector chaining**：把資料從一個向量功能單元直接轉送給另一個向量功能單元（類似 pipeline 的 data forwarding）
* 例：`LV v1`、`MULV v3, v1, v2`、`ADDV v5, v3, v4`，Load Unit、Multiplier、Adder 之間串接，不必等整個結果向量寫進暫存器才開始下一步
* 沒有 chaining 時，前一個運算的輸出不能直接當下一個運算的輸入，要等整個向量暫存器完成

---

### 向量處理的兩個實務問題

#### 問題一：資料筆數超過向量暫存器容量 -> Stripmining
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/fe60f47e-7131-4387-9911-e6fb8ef44042" />


* 做法：把迴圈拆開，讓每次迭代處理的元素數等於向量暫存器能容納的數量
* 例：527 筆資料、64 元素的向量暫存器：8 次迭代 VLEN = 64，加上 1 次迭代 VLEN = 15（需要更改 VLEN 的值）
* 這個技巧稱為 **vector stripmining**

#### 問題二：向量資料在記憶體中不是等間隔排列 -> Gather / Scatter
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/28800368-14ee-42bd-8fb0-2b2f6eca7cbd" />


* 做法：用間接定址（indirection）把元素組合/打包進向量暫存器
* 這就是 **gather/scatter** 操作；也有助於避免對稀疏向量（大量元素為 0）做無用的運算
* 要向量化的迴圈（含間接存取）：

```c
for (i = 0; i < N; i++)
    A[i] = B[i] + C[D[i]];
```

* 向量程式碼（`LVI` 為 indexed load，即 gather）：


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/27062343-94c1-4092-b7f9-309c356de7b2" />


```
LV     vD, rD        # 載入索引向量 D
LVI    vC, rC, vD    # 以 rC 為 base，用索引間接載入
LV     vB, rB        # 載入 B 向量
ADDV.D vA, vB, vC    # 做加法
SV     vA, rA        # 儲存結果
```

* 硬體通常直接實作 gather/scatter，用來處理稀疏向量（矩陣）或間接索引；向量 load/store 用一個「索引向量」加上 base 暫存器來產生位址
* Scatter 範例：索引向量 `[0, 2, 6, 7]`、資料向量 `[3.14, 6.5, 71.2, 2.71]`，寫入記憶體後 `Base+0 = 3.14`、`Base+2 = 6.5`、`Base+6 = 71.2`、`Base+7 = 2.71`，其他位置不變

---

### 迴圈中的條件運算：Masked Operations

* 問題：如果某些運算依動態條件而不該執行？

<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8a2baf7c-ab22-4a99-97fa-3bdaa418950f" />


```c
for (i = 0; i < N; i++)
    if (a[i] != 0)
        b[i] = a[i] * b[i];
```

* 做法：用 **VMASK** 決定哪些元素不能被運算：

```
VLD   V0 = A
VLD   V1 = B
VMASK = (V0 != 0)
VMUL  V1 = V0 * V1
VST   B = V1
```

* 這其實就是 **predicated execution**：執行與否取決於 mask bit

#### 另一個例子：取較大值
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7eca58d8-a0cb-44c4-94a3-076727e0e659" />


```c
for (i = 0; i < 64; ++i)
    if (a[i] >= b[i]) c[i] = a[i];
    else              c[i] = b[i];
```

SIMD 執行步驟：

1. 比較 A、B 得到 VMASK
2. 對 C 做 masked store，存入 A
3. 取 VMASK 的補數
4. 對 C 做 masked store，存入 B

#### Masked Vector Instructions 的兩種實作
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5c6054af-b67b-490b-a88b-a43e27021860" />


| 實作 | 做法 |
|---|---|
| Simple implementation | 對所有 N 個元素都執行運算，再依 mask 關閉結果的 writeback |
| Density-time implementation | 掃描 mask 向量，只執行 mask 非零的元素 |

* 投影片留下的思考題：哪一個比較好？取捨為何？（簡單實作的運算時間與元素總數成正比、與 mask 內容無關；density-time 能跳過被遮蔽的元素，但需要額外的掃描與較複雜的控制，這部分是我補充的分析，不是投影片的結論）

---

### 重點整理

* Systolic array 的共同弱點是通用性與不規則並行性；TPU 與 Cerebras 是它在機器學習時代的延伸，而資料搬移的能耗是最大瓶頸
* Flynn 分類是理解各種平行架構的座標系：SIMD 含 array 與 vector processor，systolic array 最接近 MISD
* Array 與 Vector processor 是同一個概念在「空間」與「時間」上的對偶
* Vector processor 的優勢來自：向量內無相依、一條指令帶來大量工作、記憶體存取規則；限制是只適合規則的資料並行，且記憶體頻寬容易成為瓶頸
* 實際效能高度取決於記憶體系統（banking、記憶體埠數）與 chaining：同一段程式從純量 1504 cycles 降到 79 cycles
* Stripmining、gather/scatter、masked operations 分別解決「資料太長」「資料不連續」「有條件的運算」三個實務問題

---

[回目錄](#toc)

---
<a id="m12d28"></a>

## 2026 年 12 月 28 日

## 今日進度：
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L19](https://www.youtube.com/watch?v=gy6brWRgrnM&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=24)


## 關鍵知識/詞彙：

### Stride 與 bank 數量
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6c450808-7bd3-4f2d-a0f6-2965d6266074" />


* 只要 **stride 與 bank 數量互質（relatively prime）**，而且 bank 夠多、足以涵蓋 bank 存取延遲，就能維持每 cycle 1 個元素的吞吐量
* 矩陣的儲存格式會影響 stride：
  * Row major：同一列的連續元素放在連續位址
  * Column major：同一行的連續元素放在連續位址
  * 存取「列」與「行」時需要改變 stride

### 矩陣乘法中的 Bank Conflict
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d34b0d2f-8782-43ab-b6e0-7857ff3da3ae" />


* A（4x6）與 B（6x10）都以 row-major 存放，C = A x B 為 4x10
* 載入 A 的一列：位址每次加 1，stride = 1
* 載入 B 的一行：位址每次加 10，stride = 10
* **不同的 stride 可能造成 bank conflict**

### 怎麼降低 Bank Conflict
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6939b81e-2a89-44af-a5a8-03337fa199e3" />


* 更多 bank
* 每個 bank 有更多存取埠
* 更好的資料排列，使其符合存取模式（但並不是永遠做得到）
* 更好的位址到 bank 的對應，例如隨機化對應（Rau, *Pseudo-randomly Interleaved Memory*, ISCA 1991）

---

### Array vs Vector Processor 再看一次
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/81b6ed1f-b71f-4bff-b48d-419a71afb548" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/bb616077-43bc-4655-8ea7-3aa05661f027" />


* Array 與 vector processor 的區分只是「純粹主義」式的區分
* **大多數現代 SIMD 處理器是兩者的結合**：同時在時間與空間上利用資料並行性
* GPU 就是最典型的例子

---

### Vector 處理器的執行結構

#### 用一個或多個功能單元執行 `VADD A, B -> C`
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f23ef18c-7e83-47d2-b0b7-7781231dd2f0" />


* 一個 pipelined 功能單元：每 cycle 完成一個元素（C[0]、C[1]、C[2]...依序）
* 四個 pipelined 功能單元：每 cycle 同時完成四個元素（C[0..3]、C[4..7]...），吞吐量成倍增加
* 這就是時間與空間兩個維度同時被利用

#### Vector Unit Structure：Lane
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4007cfca-fd5f-49a3-bb52-c13047c372f4" />


* 向量暫存器被**分割（partitioned）**，每個 **lane** 負責一部分元素
* 以 4 個 lane 為例：lane 0 負責元素 0、4、8...；lane 1 負責 1、5、9...；lane 2 負責 2、6、10...；lane 3 負責 3、7、11...
* 每個 lane 有自己的功能單元，並連到記憶體子系統

#### Vector Instruction Level Parallelism
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f459799f-4f0d-4fa2-8ae8-69fca5c401e0" />


* 多條向量指令的執行可以重疊
* 投影片的範例機器：每個向量暫存器 32 個元素、**8 個 lane**
* 穩態時，每 cycle 發射 1 條向量指令，同時有 load、multiply、add 三個單元在忙，**每 cycle 完成 24 個運算**（3 個單元 x 8 個 lane）

#### 自動向量化（Automatic Code Vectorization）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0daa52fd-fbf5-4ded-a4be-b2e442890c56" />


```c
for (i = 0; i < N; i++)
    C[i] = A[i] + B[i];
```

* 純量版本：每次迭代各自做 load、load、add、store
* 向量化版本：把多次迭代的同類運算合併成一條向量指令
* 向量化是**編譯期對運算順序的重新排列**，需要大量的迴圈相依性分析（loop dependence analysis）

#### Vector / SIMD 處理小結
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9d187aab-c8ef-4751-8a49-1e3e8b85664a" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5c53ed42-62ad-46bc-b7fc-6bae2e610eb9" />


* 擅長利用規則的資料層級並行性：同一個運算作用在許多元素上，向量內沒有相依性，所以能提升效能並簡化設計
* 效能提升受限於程式碼可向量化的程度；純量運算會限制整體表現，回想 Amdahl's Law（`Speedup = 1 / ((1 - f) + f / N)`）
* 趣聞：**CRAY-1 在當時是最快的「純量」機器**
* 許多既有 ISA 都有類似向量的 SIMD 運算：Intel MMX / SSEn / AVX、PowerPC AltiVec、ARM Advanced SIMD
---
### Amdahl's Law
#### 逐項拆解公式的意思

你可以想像整個程式原本跑完需要 **1 單位的時間**（例如 100 秒），並把它拆成「能分工」和「不能分工」兩部分：

- **分子的 `1`**：代表原本只用 1 顆處理器跑完這個程式所需要的總時間。
- **`f`**：代表程式中可以平行化（Parallelizable）的比例。也就是右上角圖中，中間那幾條彩色波浪線（大家可以分工一起跑的部分）。
- **`1 - f`**：代表程式中不能平行化（必須循序執行，Serial）的比例。也就是右上角圖中，上下兩條單獨的黑色波浪線（只能乖乖排隊、一顆核心慢慢跑的部分）。
- **`N`**：代表處理器數量。
- **$\frac{f}{N}$**：代表原本可以平行化的時間 $f$，現在交給 $N$ 顆處理器同時分工去跑，所以所花的時間縮小為原來的 $\frac{1}{N}$。
- **整個分母 $(1 - f) + \frac{f}{N}$**：代表加速後的總執行時間（不能加速的時間 $+$ 加速後的時間）。

---

### 直接用數字算一次就懂了

假設有一個程式原本要跑 **100 秒**，其中 **80%**（$f = 0.8$）可以平行處理，剩下 **20%**（$1 - f = 0.2$）只能單核慢慢跑：

1. **原本（1 顆處理器）：**
   需要 `100 秒`（公式裡的分子 `1`）。
2. **升級到 4 顆處理器（$N = 4$）：**
   - 不能分工的 20 秒還是要 20 秒（$1 - f = 0.2$）。
   - 可以分工的 80 秒除以 4 顆核心，變成 20 秒（$\frac{f}{N} = \frac{0.8}{4} = 0.2$）。
   - 總時間變成 $20 + 20 = 40$ 秒（分母 $0.2 + 0.2 = 0.4$）。
   - **加速倍率：** $\frac{1}{0.4} = \mathbf{2.5\text{ 倍}}$（原本 100 秒變 40 秒）。

---

### 現代 ISA 中的 SIMD 擴充

#### Packed Arithmetic（緊縮運算）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9f9f861f-ac58-4c5f-9572-773c18a7f231" />


* 一條指令同時對多筆資料做短的算術運算，常用於圖形、多媒體、影像處理
* 範例：`padd8 $s2, $s0, $s1`，把兩個 32-bit 暫存器各自當成四個 8-bit 數字，對應位置相加（`a3+b3, a2+b2, a1+b1, a0+b0`）
* **ALU 必須修改**，消除 8-bit 數值之間的進位

#### Intel Pentium MMX
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0452a841-2f59-4379-954d-02bb80f8650b" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/efa8b28a-f678-4dbf-8415-5769e38800a0" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/fe36f823-4a48-4dfd-82d5-0d9d850326f1" />


* 想法：一條指令同時處理多個資料元素，類似 array processing，但受限得多，設計目標是多媒體（圖形）運算
* 與一般 vector processor 的差異：
  * **沒有 VLEN 暫存器**（VLEN 暫存器用來決定『這一次向量指令要處理幾個元素』；硬體暫存器的最大容量是固定的，但透過 VLEN 可以動態調整實際要使用多少元素，而跨距（stride）則是由另一個暫存器負責控制。）
  * 由 **opcode 決定資料型態**：8 個 8-bit byte、4 個 16-bit word、2 個 32-bit doubleword、1 個 64-bit quadword
  * **stride 永遠等於 1** (跨距固定)
* 代表性運算（從投影片圖示）：
  * Packed compare：逐元素比較，結果是遮罩（符合條件的元素全為 1，否則全為 0）
  * Packed multiply-add（`PMADDWD`）：四組 16-bit 相乘，再把相鄰兩個乘積相加，得到兩個 32-bit 結果；可用來實作 matrix-vector 乘法

#### MMX 範例：影像疊合（Image Overlaying）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6b09d635-8f46-4186-9743-4da4796f2333" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7ef0cede-5a92-4d6b-a06a-0a42c8fd1977" />


* 目標：把影像 x 中的人物疊在影像 y 的背景上
* 作法：先用比較指令（`PCMPEQB`）產生遮罩，再用邏輯指令 `PAND`、`PANDN`、`POR` 做**條件選擇（conditional select）**，不需要分支
* 等價的純量程式碼是對每個像素判斷「如果 x 是藍色背景就用 y，否則用 x」
* 論文中的效能數字：MMX 使運算密集的內層迴圈平均快 3 到 5 倍；套用到整個應用程式，通常是沒有 MMX 的 1.5 到 2 倍；MPEG-1 視訊解碼快 1.5 倍；部分影像濾波器快超過 4 倍

#### 從 MMX 到 AMX（x86 SIMD 的演進）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7df99f67-a6c9-4888-90be-f2dc03ddccb0" />


| 擴充 | 重點 |
|---|---|
| MMX | 64-bit MMX 暫存器，處理整數 |
| SSE（Streaming SIMD Extensions） | SSE-1：128-bit XMM 暫存器，整數與單精度浮點；SSE-2：雙精度浮點；SSE-3、SSSE-3、SSE-4：新增指令與 shuffle 運算 |
| AVX（Advanced Vector Extensions） | AVX：256-bit 浮點；AVX2：256-bit 加上 FMA（Fused Multiply Add）；AVX-512：512-bit |
| AMX（Advanced Matrix Extensions） | 為 AI/ML 工作負載設計，2 維暫存器，tiled matrix multiply unit（TMUL） |

---

### 機器學習加速器中的 SIMD

#### Cerebras Wafer Scale Engine（WSE）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/599ef022-59a9-4600-8b81-ff2669766ffb" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a7626fe1-f91d-432c-b7f7-dbf0c5187f0b" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8f2c237e-f352-4a3f-8c8c-a43c6657e97e" />


| 世代 | 核心數 | 電晶體數 | 面積 | 其他 |
|---|---|---|---|---|
| WSE（2019） | 400,000 | 1.2 兆 | 46,225 mm2 | 對照：NVIDIA TITAN V 為 211 億電晶體、815 mm2 |
| WSE-2（2021） | 850,000 | 2.6 兆 | 46,225 mm2 | 對照：NVIDIA Ampere GA100 為 542 億電晶體、826 mm2 |
| WSE-3（2023） | 900,000 | 4 兆 | 46,225 mm2 | 125 petaflops AI 算力、44 GB 晶片內記憶體、21 PB/s 記憶體頻寬、214 Pbit/s fabric 頻寬、台積電 5nm |

* **把神經網路對應到整片晶圓是一大挑戰**：存在多種可能的 mapping，同一片晶圓上不同區域的 die 負責神經網路的不同層，整體像是一台 **MIMD 機器**（Size, Place, and Route）


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e17e8d7e-cdc7-4c13-841e-b7ba221c5e02" />



* **MIMD 機器，搭配 SIMD 處理器**（Rocki et al., SC 2020）：


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0f5214f8-9e8b-4545-bfa8-5447c2d3119d" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f71f4549-65a8-4202-9b74-7f32373fe402" />



  * 分散式記憶體（沒有共享記憶體），2D mesh 互連
  * 每個處理單元是 **4-way SIMD**（16-bit 浮點運算元），有 48 KB 本地 SRAM
  * 內含 4-way SIMD 的 fused multiply-accumulate（FMAC）單元，適合 AXPY：`y = a * x + y`

#### FPGA 加速器：Microsoft Project Brainwave
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e240e1df-bd6a-4454-a1c0-55cd406c1d14" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3eb4e271-0b61-44c2-9442-705aa78bca60" />


* 在 FPGA 上實作「軟」向量處理單元（soft vector processing units）
* 投影片的圖說：Brainwave NPU 是一個「mega-SIMD」向量處理器架構，由一個依序執行的控制處理器非同步地控制鄰近的功能單元；核心是密集的 matrix-vector multiplication 單元（MVU），能在低 batch 下維持高使用率
* 投影片引用的結果：在 Intel Stratix 10 FPGA 上，batch 1 時達到約 39.5 teraflops 的有效效能

---

### GPU 的演進與規模
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5967e45b-c5f1-4d68-92d1-e34deb74211e" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8206deee-34b6-4ebc-a530-a1fd7bf82b38" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e603d5f2-6852-44ef-9069-c2dd5278511c" />


* NVIDIA 各代 GPU（投影片圖，數字為圖中標示）：

| 世代 | 電晶體數 | 面積 | 製程 |
|---|---|---|---|
| Volta | 超過 210 億 | 815 mm2 | TSMC 12nm FFN |
| Ampere | 超過 540 億 | 826 mm2 | TSMC N7 |
| Hopper | 超過 800 億 | 814 mm2 | TSMC 4N |
| Blackwell | 超過 2080 億 | 超過 1600 mm2 | TSMC 4NP |

* **需要多顆 GPU 處理大型工作負載**：投影片圖顯示 AI 模型大小呈指數成長，十年內成長約 70,000 倍，已進入兆參數等級
* NVLink 互連的演進：2016 年 Hybrid Cube Mesh；2022 年第 3 代 NVLink Switch，8 顆 GPU 全連接；2024 年第 4 代 NVLink Switch Chip，72 顆 GPU 全連接
* 以上都出自 NVIDIA Blackwell 平台的 Hot Chips 2024 簡報

---

### 核心觀念：GPU 底層是 SIMD 引擎，但用「執行緒」寫程式
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/59afcd56-3616-4570-8c09-ac6db2c6db4f" />


* GPU 的指令 pipeline 運作起來像 SIMD pipeline（例如 array processor）
* 但**程式設計是用 thread，而不是 SIMD 指令**

#### Programming Model vs Execution Model
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0078ed1e-8841-4a97-a92d-06a5697f279c" />


| | 定義 | 例子 |
|---|---|---|
| Programming Model（軟體） | 程式設計師如何表達程式 | Sequential（von Neumann）、Data Parallel（SIMD）、Dataflow、Multi-threaded（MIMD、SPMD） |
| Execution Model（硬體） | 硬體底層如何執行程式 | Out-of-order、Vector processor、Array processor、Dataflow processor、Multiprocessor、Multithreaded processor |

* **兩者可以非常不同**：
  * von Neumann 模型由 OoO 處理器實作
  * **SPMD 模型由 SIMD 處理器（GPU）實作**

---

### 同一段迴圈的三種程式模型

```c
for (i = 0; i < N; i++)
    C[i] = A[i] + B[i];
```

#### 模型 1：Sequential（SISD）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/43588f85-1ff7-4431-b706-82fe0151d050" />


* 可執行於 pipelined 處理器、OoO 處理器（不同迭代同時存在於 instruction window，硬體等於**動態展開（unroll）迴圈**），或 superscalar / VLIW 處理器

#### 模型 2：Data Parallel（SIMD）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4441b6ab-f511-441e-9667-1680b67de8d2" />


```
VLD  A -> V1
VLD  B -> V2
VADD V1 + V2 -> V3
VST  V3 -> C
```

* 觀察：每次迭代彼此獨立
* 想法：由程式設計師或編譯器產生 SIMD 指令，一次對不同迭代的資料執行同一條指令
* 最適合由 SIMD 處理器（vector、array）執行

#### 模型 3：Multithreaded（MIMD / SPMD）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ed65df09-670a-443e-ba4e-1d1cca355926" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9fc6c3ba-0aa5-4a93-9931-3c6f4449c8c1" />


* 同樣觀察到迭代獨立，**由程式設計師或編譯器為每次迭代產生一個 thread**，每個 thread 做同樣的事，只是資料不同
* 可以在 MIMD 機器上執行
* 這個模型也稱為 **SPMD（Single Program, Multiple Data）**，也可以在 **SIMT 機器**（Single Instruction, Multiple Thread）上執行

---

### GPU 是 SIMD（SIMT）機器
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ebe5fdfd-ec39-4061-aed9-9b9bccb29212" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c45abe7f-ffee-42cf-9ef0-8195255d33b6" />


* GPU 本質上是 SIMD 機器，但**不用 SIMD 指令寫程式**，而是用 thread（SPMD 程式模型）
* 每個 thread 執行相同的程式碼，但處理不同的資料；**每個 thread 有自己的 context**，可以被獨立處理、重新啟動、執行
* 一群在執行同一條指令（相同 PC）的 thread，會被硬體動態分組成一個 **warp（wavefront）**
* **Warp 本質上就是由硬體形成的一個 SIMD 運算**
* 以 `C[i] = A[i] + B[i]` 為例：Warp 0 依序在 PC X（load）、X+1（load）、X+2（add）、X+3（store）上推進

#### SIMD vs SIMT 執行模型
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f561f210-ab3f-4664-9c84-cee96ce3202c" />


| | SIMD | SIMT |
|---|---|---|
| 指令流 | 單一條循序的 SIMD 指令流，每條指令指定多筆資料輸入（`[VLD, VLD, VADD, VST], VLEN`） | **多條**純量指令流（thread），由硬體動態分組成 warp（`[LD, LD, ADD, ST], NumThreads`） |

**SIMT 的兩大優點**：

1. 可以**分別處理每個 thread**：能以任何一種純量 pipeline 獨立執行每個 thread，也就是 MIMD 處理
2. 可以**彈性分組**：把真正要執行同一條指令的 thread 動態分在一起，最大化 SIMD 處理的好處

---

### Warp 層級的 Fine-Grained Multithreading

#### 數量關係
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c1f2f9d4-1e30-4133-82d1-67b4fd0a78e0" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ae4d7aeb-185a-45c2-99df-a2fbf6009e07" />


* 假設一個 warp 有 32 個 thread
* 如果有 32K 次迭代，每個 thread 負責 1 次迭代，就有 **1K 個 warp**（例：Warp 0 負責迭代 0 到 31，Warp 1 負責 32 到 63，Warp 2 負責 64 到 95，Warp 3 負責 96 到 127）
* 這些 warp 可以**交錯（interleave）執行於同一條 pipeline**，也就是 warp 的 fine-grained multithreading
* 同一個 warp 內的所有 thread 彼此獨立，可以順暢地在 FGMT pipeline 中執行

#### 回顧 Fine-Grained Multithreading
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0193d480-033a-45f7-b6cf-eb2482c8631e" />


* pipeline 的每個階段都放著來自「不同、完全獨立的 thread」的指令
* 每個 thread 需要自己的 PC 與 register file，再加上 mux 與控制邏輯

#### Warp 與延遲隱藏（Latency Hiding）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b6b7ddd0-ca11-42ca-bb23-afd32f852e5d" />


* **Warp**：一組執行同一條指令（作用在不同資料元素）的 thread，也就是 SIMT（NVIDIA 的說法）；所有 thread 跑同樣的程式，共用一個 PC


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e04b0a95-a13f-4d72-a6e5-4b3a01b3dcbc" />


* GPU 高階結構：多個 Shader Core，透過 interconnection network 連到多個 memory controller 與 GDDR3；每個 Shader Core 內有 (PC, Mask)、I-Cache、Decode，後接多條純量 pipeline 組成的 SIMD 執行單元


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/11b578ea-fa7b-4d8a-9509-8263898247fb" />


* **用 warp 層級的 FGMT 隱藏延遲**：
  * pipeline 中每個 thread 同時只有一條指令（不需要 interlocking）
  * 當某個 warp 遇到 cache miss 去存取記憶體階層時，就**切換去執行其他可執行的 warp**
  * 所有 thread 的暫存器值都留在 register file 裡
  * FGMT 讓 pipeline 保持簡單，並容忍很長的延遲
  * 目標情境：數百萬個 thread 同時處理同一張大型影像或影片

---

### Warp 的執行與 Vector 的對照
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3f847497-bfb7-4504-8e8e-1f5505a5ffd9" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6a9b2e93-5618-4deb-8adb-4ba6b7bc93ed" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6e470c3b-5148-461c-ad19-5345319caf18" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c3c7c8d8-bd9b-4529-8f76-dc69633ecf5a" />


| Vector 處理器 | GPU（Warp） |
|---|---|
| `VADD A, B -> C`，可用一個或四個 pipelined 功能單元執行 | 32 個 thread 的 warp 執行 `ADD A[tid], B[tid] -> C[tid]`，同樣可用一個或四個功能單元 |
| Vector unit 的 lane：lane 0 放元素 0、4、8... | GPU SIMD 執行單元：lane 0 放 **thread ID 0、4、8... 各自的暫存器**，以此類推 |
| Vector ILP：32 元素/暫存器、8 lane，穩態每 cycle 24 個運算 | Warp ILP：**32 thread/warp、8 lane**，每 cycle 發射 1 個 warp，穩態每 cycle 完成 24 個運算（W0、W1、W2... 分散在 load、multiply、add 三個單元） |

* 結論：**warp 的執行方式與向量指令的執行非常相似**，差別在於 GPU 的每個 lane 用的是「每個 thread 各自的暫存器」，向量處理器用的是「分割後的向量暫存器」

#### SIMT 的記憶體存取（Load / Store）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c319f661-a083-4ce8-a27b-01b3991935be" />


* 不同 thread 執行同一條指令時，**用自己的 thread id 去索引**，存取不同的資料元素
* 範例：N = 16、每個 warp 4 個 thread、共 4 個 warp，thread 0 到 15 分別存取資料元素 0 到 15
* 為了達到最高效能，記憶體需要提供足夠的頻寬（每 cycle 的元素數）來匹配運算單元的吞吐量

---

### GPU 程式設計：Warp 不會暴露給程式設計師
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5ddfffdb-1370-4e19-8831-9dda32b622c0" />


* 程式結構：CPU（host）上跑序列或少量並行的程式碼；GPU（device）上跑大規模並行的區段，稱為 **kernel**，由多個 **block of threads** 組成
* 啟動方式：`KernelA<<<nBlk, nThr>>>(args);`

#### 範例對照（簡化）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1a6bdf2f-a0c0-4923-a068-689f19ea4f66" />


CPU 程式碼：

```c
for (ii = 0; ii < 100000; ++ii) {
    C[ii] = A[ii] + B[ii];
}
```

CUDA 程式碼（有 100000 個 thread）：

```c
__global__ void KernelFunction(...) {
    int tid = blockDim.x * blockIdx.x + threadIdx.x;
    int varA = aa[tid];
    int varB = bb[tid];
    C[tid] = varA + varB;
}
```

* 迴圈消失了，每個 thread 用 `tid` 算出自己負責哪一筆資料

#### 較完整的範例：矩陣相加
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7f795453-1c2b-46f9-b94b-08e270aa48f8" />


* CPU 版本用雙層迴圈走過 N x N 的元素
* GPU 版本用 `blockIdx`、`blockDim`、`threadIdx` 算出 `i` 與 `j`，檢查 `i < N && j < N` 後做 `c[index] = a[index] + b[index]`
* `main` 中用 `dim3 dimBlock(blocksize, blocksize)` 與 `dim3 dimGrid(N/dimBlock.x, N/dimBlock.y)` 設定 block 與 grid，再用 `add_matrix<<<dimGrid, dimBlock>>>(a, b, c, N)` 啟動

#### 從 Block 到 Warp
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5a7b989d-684e-4687-91dc-eeb1520f5007" />


* GPU 的核心是一條 SIMD pipeline（NVIDIA Fermi 架構）：Streaming Processor（SP），許多 SP 組成 **Streaming Multiprocessor（SM）**
* **Block 會被切分成 warp**：每個 warp 是 32 個 thread 的 SIMD/SIMT 單元（t0 到 t31）
* 程式設計師看到的是 block 與 thread，warp 是硬體內部的分組

---

### Warp-based SIMD vs 傳統 SIMD
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b25b406e-d1d2-4db1-8e8e-d5beeabc40ff" />


| | 傳統 SIMD | Warp-based SIMD（GPU） |
|---|---|---|
| 執行緒數 | 單一 thread | 多個純量 thread，以 SIMD 方式執行（同一指令） |
| 同步性 | 循序指令執行，SIMD 指令內為 lock-step | **不一定是 lock-step** |
| 單獨處理 | 沒有額外 thread | **每個 thread 可以被個別處理**（例如放進不同的 warp） |
| 程式模型 | SIMD；軟體需要知道向量長度 | 不是 SIMD；**軟體不需要知道向量長度** |
| ISA | 包含 vector / SIMD 指令 | **ISA 是純量的**，SIMD 運算由硬體動態形成 |
| 彈性 | 較固定 | 支援 multithreading 與 thread 的彈性動態分組 |

* 本質上：**SPMD 程式模型實作在 SIMD 硬體上**

#### SPMD
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/97bfa3ba-ece6-43c9-b1eb-e4d984385a68" />


* Single Procedure/Program, Multiple Data：這是**程式模型**，不是電腦組織
* 每個處理單元執行同一個程式，但處理不同的資料；程式之間可以在特定點同步（例如 barrier）
* 多條指令流執行同一個程式，各自 1) 處理不同資料，2) 執行時可以走不同的控制流程路徑
* 許多科學計算應用以這種方式撰寫，並跑在 MIMD 硬體（multiprocessor）上；現代 GPU 以類似方式撰寫，跑在 SIMD 硬體上

---

[回目錄](#toc)

---
<a id="m12d29"></a>

## 2026 年 12 月 29 日

## 今日進度：
### 資料：
1. [Digital Design and Computer Architecture(Spring 2025)](https://safari.ethz.ch/ddca/spring2025/doku.php?id=start)
2. [Digital Design and Computer Architecture, David Harris and Sarah Harris](https://www.sciencedirect.com/book/9780123704979/digital-design-and-computer-architecture)

### 影片：
1. [Digital Design and Computer Architecture(Spring 2025) L19](https://www.youtube.com/watch?v=f4O6vcXCZx8&list=PL5Q2soXY2Zi9Eo29LMgKVcaydS7V1zZW3&index=25)


## 關鍵知識/詞彙：
### 本堂課定位

承接 Lecture 19 的 GPU 基本概念（SPMD 程式模型、SIMT、warp、warp 層級 FGMT），這堂課處理兩件事：

1. GPU 的一個核心效能問題：**warp 內的 thread 走不同路徑（branch divergence）**，以及硬體上的改善方法
2. 真實 NVIDIA GPU 從 GTX 285 到 Blackwell 的演進

回顧兩個要點：


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8798ec21-0e8a-4907-b392-a5abe0d86590" />


* SPMD 是**程式模型**：每個 thread 做同一個程式，處理不同資料，執行時可以走不同的控制流程
* SIMD：單一指令流，每條指令指定多筆資料（`[VLD, VLD, VADD, VST], VLEN`）；SIMT：多條純量指令流（thread），由硬體動態分組成 warp（`[LD, LD, ADD, ST], NumThreads`）

---

### Branch Divergence（分支分歧）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/928b0608-49a1-4836-8452-ec7bc284d4ab" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5746a5fb-2a02-4147-89e3-4d8b138f9205" />

* 在 warp-based SIMD 中，每個 thread 都可以有條件分支，**不同 thread 可能走不同的控制流程路徑**（例：控制流程圖 A、B、C、D、E、F、G，同一個 warp 的 4 個 thread 在 B 之後分別走到 C、D、F）
* GPU 用 SIMD pipeline 來節省控制邏輯的面積，把純量 thread 分組成 warp；**當同一個 warp 內的 thread 分支到不同路徑，就發生 branch divergence**
* 本質上跟**條件式 / predicated / masked execution** 相同，可以回想上一週的 Vector Mask 與 Masked Vector Operations：兩條路徑要依序執行，每次只讓屬於該路徑的 thread 啟用

#### SIMD Utilization（SIMD 使用率）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/86856f82-26df-44c6-89ff-76600fa13998" />


* 定義：**執行有用運算（也就是屬於 active thread）的 SIMD lane 所占的比例**
* 分歧會讓某些 lane 在某一段時間閒置，使用率因此下降

#### 考題範例（ETH, 2022 年 8 月）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2e102d4e-65e2-4f4a-8a37-fa7e8ad3fb04" />


投影片附了一題 GPU 與 SIMD 的期末考題：

* 一個 warp 有 32 個 thread，GPU 有 32 條 SIMD lane
* 迴圈 `for (i = 0; i < 1024; i++)`，每個 thread 負責一次迭代；迴圈內有 `A[i] = B[i] * C[i]`、一個依條件執行的 `if` 區塊（內含 instruction 3 到 k+2），以及最後的 `C[i] = C[i] - 1`
* 第 (a) 小題：需要幾個 warp？每個 thread 做一次迭代，所以 `1024 / 32 = 32` 個 warp
* 後面的小題要問在不同條件下的 SIMD 使用率，投影片只放題目沒有解答，這份筆記不代解

---

### Dynamic Warp Formation / Merging（動態 warp 形成與合併）

#### 動機與想法
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e9415d73-2e29-4cd7-a774-79209ea23f1a" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d20b4fd6-7835-4efd-85e8-549d4eefae4f" />


* **每個 thread 彼此獨立**，所以如果有很多 thread，就能找到「目前在同一個 PC」的 thread，並動態把它們組成一個新的 warp
* 這樣能**減少分歧、提升 SIMD 使用率**
* 想法：分歧之後，**動態合併正在執行同一條指令（同一個 PC）的 thread**，用正在等待的 warp 形成新的 warp；只要走向每條路徑的 thread 夠多，就能形成滿的新 warp
* 參考：Fung et al., *Dynamic Warp Formation and Scheduling for Efficient GPU Control Flow*, MICRO 2007

#### 範例（Tor Aamodt 的投影片）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1688203f-29a8-4cfe-ad66-b8b4e03e62b0" />


* 兩個 warp x 與 y，各 4 個 thread，執行一張有分歧的控制流程圖（A 之後分到 B；B 之後分到 C、D、F；再合到 E、G）
* 圖中用 `x/1110`、`y/0011` 這類標記表示 warp x 與 y 在該 basic block 中各 thread 的啟用遮罩
* 執行時間線（每格代表一個 warp 在某個 basic block 的執行）：
  * Baseline：`A A B B C C D D E E F F G G A A`（16 格）
  * Dynamic Warp Formation：`A A B B C D E E F G G A A`（13 格）
* 節省的來源：在 basic block C、D、F 等位置，原本 x 與 y 各自只有部分 thread 啟用，動態形成「由 warp x 與 y 的 thread 混合而成的新 warp」之後，兩次執行可以併成一次

#### 硬體限制
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9c751447-9756-4b27-b616-b030ea79c2e8" />


* 問題：**能把任何一個 thread 彈性地搬到任何一條 lane 嗎？**
* 從投影片的圖來看：每條 lane 旁邊的暫存器儲存的是特定 thread ID 的暫存器（例如 lane 0 對應 thread 0、4、8...，lane 1 對應 1、5、9...）。投影片以問題形式提出，這個結構暗示 thread 與 lane 的對應是受限的，這就是「硬體限制了 warp 分組的彈性」

---

### Large Warps 與 Two-Level Warp Scheduling

* 論文：Narasiman, Lee, Shebanow, Miftakhutdinov, Mutlu, Patt, *Improving GPU Performance via Large Warps and Two-Level Warp Scheduling*, MICRO 2011

#### GPU 資源使用率不足的兩大原因
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e551d62e-cdc1-4f18-9a1f-0fe4910cdb7a" />


1. Branch divergence
2. **長延遲運算**（例如記憶體存取）

#### Two-Level Warp Scheduling（兩層式 warp 排程）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ae622605-3d10-4a2c-b5c4-4c47599cbebc" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e50b46c7-eb03-4423-9e96-b404f0aef0fc" />


* 問題：用 round-robin 排程 16 個 warp 時，所有 warp 差不多同時發出記憶體請求（Req Warp 0 到 Warp 15），結果是**所有 warp 一起計算、一起等記憶體、再一起計算**，等待期間沒有可做的事
* 解法：**把 warp 分成較小的群組（fetch group）排程**。投影片範例是 2 個 fetch group，每組 8 個 warp，採用兩層 round-robin：
  * 組 0 在計算時，組 1 的請求已經在記憶體系統中處理
  * 兩組的計算與等待時間錯開，**節省 cycle（Saved Cycles）**
* 結論：排程較小的 warp 群組，可以減少長延遲運算造成的停頓

#### Large Warps（大型 warp）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/988e85e5-0bf2-4e4c-a2a6-357d65c14bca" />


* 想法：**用更大的 warp 減少 branch divergence**，並在 decode 階段依遮罩把大 warp 動態拆成多個 sub-warp
* 範例：一個大 warp 的遮罩依各 thread 是否啟用，被拆成 sub-warp 0、1、2，每個 sub-warp 的遮罩都盡量是全 1，也就是更滿的 SIMD 執行

---

### NVIDIA GPU 實例與演進

#### 對照用語

| NVIDIA 說法 | 一般說法 |
|---|---|
| Stream processor | SIMD functional unit（lane） |
| Streaming Multiprocessor（SM） | Core |
| SIMT execution | 以 thread 程式模型在 SIMD 硬體上執行 |

#### GeForce GTX 285（2009 年代）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7b164d1e-fae1-4d3b-b2e2-eb89958ee851" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/25b04cb4-972a-45c6-9cc6-279b4c6a9476" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5fccf75e-d4d9-4f28-8d1f-24e07e5d2b6d" />


* 240 個 stream processor = **30 個 core x 每個 core 8 個 SIMD functional unit**
* 每個 core：
  * **64 KB** 儲存 thread context（暫存器）
  * **每 32 個 thread 為一組共用指令流（一個 warp）**，執行同一條指令
  * 最多 **32 個 warp** 以 FGMT 方式交錯執行
  * 最多可存放 **1024 個 thread context**
* 整片 GPU：30 個 core 共 **30,720 個 thread**（`30 x 1024`）


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6b0b6ae4-7f24-45d5-b957-e98717abecab" />



#### Tesla V100（2017）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/48697c74-19b0-4855-9529-689f834776ca" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b21855fd-ed27-428b-82e3-5d849c033503" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/16c3b9ee-8089-40e5-8988-bac1f05b6380" />


* 5120 個 stream processor = **80 個 core x 64 個 SIMD functional unit**
* 新增 **Tensor Core**（為機器學習設計）
* 每個 core 的效能：15.7 TFLOPS 單精度、7.8 TFLOPS 雙精度、**125 TFLOPS 深度學習（Tensor cores）**


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0be16a17-35d7-4fe5-8408-5f8644cf348f" />


**Tensor Core 微架構（Volta，研究論文提出的模型：Raihan, Goli, Aamodt, ISPASS 2019）**

* 每個 warp 使用 **2 個 tensor core**
* 每個 tensor core 含 **2 個 octet**：每個 tensor core 有 16 個 SIMD unit（每個 octet 8 個）
* **每個 tensor core 每 cycle 做一次 4x4 矩陣乘加（matrix-multiply and accumulate）**
* 與傳統 SIMD 的差異：**暫存器內容不是各 thread 私有，而是在 warp 內共享**

**補充：Edge TPU（Systolic Array for ML）**


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d7e99383-ae4c-4cdc-99dc-ef35983093b5" />


* 投影片拿它跟 GPU 的 tensor core 做對照：Edge TPU 是 **64x64 的 PE array，2 TFLOP/s，4 MB 晶片內 buffer**，資料從 DRAM 經 buffer 進入 PE array，輸入 activation 與參數相乘得到輸出 activation
* 相關背景可回顧 17b 的 Systolic Array 筆記

#### A100（2020）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b89a6c5b-5ec3-42ed-bf4b-d34420e0caeb" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7b145c9f-43c3-4cc5-a6b9-41b6e1828f46" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7913dfdb-82ad-4a2e-a0d1-d4bfb548aef3" />


* 6912 個 stream processor = **108 個 core x 64**（完整晶片最多 128 個 core），40 MB L2 cache
* Tensor core 新增：**支援 sparsity（稀疏）**、新的浮點格式 **TF32**
* 每個 core 效能：19.5 TFLOPS 單精度、9.7 TFLOPS 雙精度、**312 TFLOPS 深度學習**

#### H100（2022）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7fd960e8-6d34-40bd-b6c2-7ec8c0caec88" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ca4aa0d9-9491-4baf-a3a9-4eadff3cca57" />


* 完整 GH100 有 **144 個 core**，60 MB L2 cache
* 效能（投影片標註為初步估計）：48 TFLOPS 單精度、24 TFLOPS 雙精度、**800 TFLOPS（FP16, Tensor Cores）**
* Tensor core 支援 FP8 等多種精度（投影片圖示：可分配 1 個 bit 給 range 或 precision，並支援多種累加器與輸出型態）

#### Blackwell B200（最新）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8cb1876e-c2a8-4631-a0b7-79d78c262f01" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b65e7f99-c2d2-4c43-9d1b-8b01da860d1c" />


* **160 個 SM**
* **8 TB/s HBM3e，最高 192 GB**
* 180 / 90 TFLOPS（FP32 / FP64）
* 投影片 p.38 的照片是 **GB200**，圖說寫著「兩顆 GPU、一顆 CPU、一張板子」（Image: NVIDIA）

#### 演進趨勢
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/54fd75b3-52d2-4b51-a5e2-944062a2e1ac" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8bf80c52-a5f1-4787-b043-75983212d93f" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8dc83cbf-430f-42e6-8b56-755fdf5384a4" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5fb7c7bc-4d89-42cd-a47e-ef6b0e3f7a9f" />


* 演進圖（GTX 285 2009 到 H100 2022）：**功能單元（stream processors）數量與 GFLOPS 都隨世代快速成長**，近年的 P100、V100、A100、H100 成長尤其明顯
* 搭配 Lecture 19 的資訊：電晶體數從 Volta 的 210 億成長到 Blackwell 的 2080 億，AI 模型大小十年成長約 70,000 倍，NVLink 讓更多 GPU 互連成單一大系統

---

### Food for Thought
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/92ea1d3a-3b54-4489-a315-7442f750b2f6" />


投影片留下的比較題：

* **GPU vs Systolic Arrays（vs FPGA）**：哪一個更適合機器學習？哪一個更適合影像/視覺處理？各自利用哪種並行性？取捨為何？
* 呼應這堂課的 Tensor Core 與 Edge TPU 對照，沒有給標準答案

---

### 計算系統的三個關鍵元件
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3adf3e43-c473-4062-8cec-d6f9ff341b10" />


* 依 von Neumann 等人 1946 年的論文：**Computation（運算）、Communication（通訊）、Storage / Memory（儲存）**
* 對應回「電腦是什麼」：處理（控制 + datapath）、記憶體（程式與資料）、I/O
* 這堂課接下來的主角是 **Memory**

---

### 現代晶片與系統有很大比例是記憶體
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/97cf9083-9555-4ef0-88a1-5f644046af02" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/50dfd5ea-992b-4e23-a8c5-22164b749ff8" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6ae5ea21-5e23-471a-b6b8-5d9640c7eff3" />


投影片用一系列 die 照片說明：晶片面積與系統中，記憶體占了很大比例。

| 例子 | 重點 |
|---|---|
| AMD Barcelona（2006） | 四個 core，每個 core 旁有 L2 cache，另有共享 L3 cache、DRAM controller 與 DRAM 介面 |
| Apple M1（2021） | 4 個高效能 Firestorm core + 12 MB L2、4 個高效率 core + 4 MB L2、8-core GPU、System Level Cache、16-core Neural Engine |
| Apple M1 Ultra 系統（2022） | 系統由 Storage、DRAM、大量 SRAM 組成 |
| Intel Pentium Pro（1995） | 多晶片模組：處理器晶片旁邊另有一顆 Level 2 cache 晶片 |
| Intel Pentium 4（2000） | die 上有大片 L2 cache |
| AMD Ryzen 5000（2020） | 8 核心 / 16 執行緒；L1 每核 32 KB、L2 每核 512 KB、L3 共享 32 MB |
| AMD 3D V-Cache（2021） | 在 8 核心 Zen 3 上再堆疊一顆 64 MB 的 L3 cache die，透過 **TSV（Through Silicon Vias）** 連接，L3 從 32 MB 增為 96 MB |
| IBM POWER10（2020） | 15 到 16 個核心、每核 8 個執行緒；L2 每核 2 MB、L3 共享 120 MB |
| NVIDIA Ampere（2020） | 128 個 SM；每個 SM 有 192 KB 的 L1 cache / scratchpad（可當 L1 與（或）scratchpad）；L2 共享 40 MB |
| Cerebras WSE（2019） | 40 萬個核心、18 GB 晶片內記憶體、9 PB/s 記憶體頻寬（對照最大 GPU TITAN V：211 億電晶體、815 mm2） |
| Cerebras WSE-2（2021） | 85 萬個核心、40 GB 晶片內記憶體、20 PB/s 記憶體頻寬（對照 Ampere GA100：542 億電晶體、826 mm2） |

**結論（p.25）**：系統的大部分資源都花在**儲存與搬移資料**上，但系統**仍然被記憶體卡住**。


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/882c325c-a8d5-4324-8094-7931ce522d32" />


---

### 記憶體對效能至關重要

#### 這門課裡已經一再看到記憶體的影響
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0ef629da-9062-4cbf-8c23-df9bcb73820f" />


* Pipeline 中與 load 相關的 stall（即使假設神奇的「1 cycle」記憶體）
* OoO 處理器中的 load/store 處理、OoO 對記憶體延遲的容忍
* VLIW 因長延遲記憶體運算而 stall、編譯器的 memory bank disambiguation
* SIMD 處理器需要很多 memory bank
* GPU 的暫存器檔案與高頻寬記憶體系統、現代 systolic array 的高頻寬記憶體
* 用 fine-grained multithreading 容忍記憶體延遲

#### 根本原因：運算被資料卡住（Computing is Bottlenecked by Data）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6111c917-6cb1-4718-9a07-b9870a4b5cd8" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a2cd0938-ebea-441e-931f-57c90355eabd" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/0120b461-b6fb-46a3-9db1-2c31726cbc5c" />


* 重要的工作負載都是資料密集：ML/AI、基因體學、資料分析、資料庫、圖形分析等
* 它們需要快速且有效率地處理大量資料；資料量成長快，**產生的資料比我們處理得過來的還多**，而且我們想對更多資料做更複雜的分析
* 投影片圖：神經網路的記憶體需求（以 GB 計）在短短幾年內**增加約 4 個數量級**；總訓練運算量在 2 年內增加約 **1800 倍**

#### 應用面向
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/fb4dda09-d937-4a09-8400-23a80433cdc6" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/607ff884-0dca-4b05-adbd-901145c0d7cd" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/75af14f1-88e1-4d0d-967b-1199e3f7c5e3" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ef691b62-ba5c-40aa-8e60-60f5cd7eeb36" />


* 受記憶體瓶頸影響的工作負載：In-memory databases、Graph/Tree processing、In-memory data analytics、Datacenter workloads
* Google 消費性裝置工作負載：Chrome、TensorFlow Mobile、VP9 影片播放與擷取，同樣是記憶體瓶頸
* **基因體學**：定序成本下降使基因體數量激增（The Economist 圖：2014 年 229,000、2015 年 422,000、2016 年 952,000、2017 年 1,620,000 個基因體被定序）；流程為 定序（產生數十億條短 read）、讀取對位（read mapping / alignment，對照參考基因體）、變異偵測、科學發現，其中 **read alignment 受記憶體瓶頸限制**

#### 效能面向
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/7106ee43-1409-40e0-86e4-7da4bf10b024" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/943becc7-eec3-45c8-aea5-1406bf259104" />

* Richard Sites，**"It's the Memory, Stupid!"**（Microprocessor Report, 1996）：Alpha 團隊在 1988 年預估 25 年內每年約 32% 的效能成長，其中 10 倍來自時脈、10 倍來自多重指令發射、10 倍來自多處理器；他預期**未來十年記憶體子系統將成為微處理器唯一重要的設計議題**


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1ee67839-7c28-4b0d-8d7e-e6d7ecf7f397" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/82bab387-53d6-4432-b7c3-3daa4db3bb02" />


* Runahead Execution（Mutlu et al., HPCA 2003；2021 年獲 HPCA Test of Time Award）：投影片圖顯示在 128 個 entry 的指令視窗下，執行時間中有很大一段是被 **L2 miss** 造成的 full-window stall


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/50ca6611-ff8a-44ee-8234-e955c1e55737" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/e345ea4c-e6ed-4abd-91cc-a20c2aca89ff" />


* **Google 資料中心工作負載（Kanev et al., ISCA 2015）**：pipeline slot 的大部分落在 back-end bound，圖說指出**有一半的 cycle 花在等 cache**

---

### 記憶體對能耗至關重要

#### 資料搬移 vs 運算的能耗
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/074cce7a-0900-4581-a466-2a32d26cbed5" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/8b2b452a-abe4-4915-bcef-e9c7cd17755f" />


* 投影片（Dally, HiPEAC 2015）標示：64-bit 雙精度運算約 20 pJ；256-bit 晶片內匯流排傳輸約 26 pJ 到 256 pJ；256-bit 存取 8 kB SRAM 約 50 pJ；高效率晶片外連結約 500 pJ；**DRAM 讀寫約 16 nJ**
* 結論：**一次記憶體存取消耗的能量，約是一次複雜加法的 100 到 1000 倍**（"Communication Dominates Arithmetic"）

#### 32-bit 運算能耗表（Han et al., EIE, ISCA 2016）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/dc8b6f74-0d01-4db8-a65f-23d8b73a60c1" />


| 32-bit 運算 | 能耗（pJ） | 相對於整數加法 |
|---|---|---|
| ADD（整數） | 0.1 | 1 |
| ADD（浮點） | 0.9 | 9 |
| Register File | 1 | 10 |
| MULT（整數） | 3.1 | 31 |
| MULT（浮點） | 3.7 | 37 |
| SRAM Cache | 5 | 50 |
| DRAM | 640 | **6400** |

* 結論：**一次（DRAM）記憶體存取約消耗整數加法 6400 倍的能量**


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/576554d9-41c4-4398-97f2-b9f5ec385089" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6015a5ed-81f4-4ec4-83fa-7d2df3d7d00c" />


#### 實際系統中的數字
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a29f71ad-f952-4a4a-8f33-8e16bfe89a66" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/613c7adc-4c33-49ba-a354-c81239d36924" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f9327d14-39f2-4769-85c7-8f58a1051a72" />


* Google 消費性裝置工作負載（Boroumand et al., ASPLOS 2018）：**62.7%** 的系統總能耗花在資料搬移
* Google 邊緣裝置神經網路模型（Boroumand et al., PACT 2021）：在大型 ML 模型中，**超過 90%** 的系統總能耗花在記憶體
* 因此有 **Processing in Memory（PIM）**：把運算搬到資料旁邊，達到更快、更省能（投影片引用 ETH 的新聞報導）

---

### 記憶體對可靠性、安全、安全性至關重要

#### 可靠性
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/54e03181-1c52-41bf-9cac-394f3cd992f8" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b00e5231-1423-4797-b979-1d22d6dcb885" />


* 資料來自 Facebook 全球所有伺服器（Meza et al., DSN 2015）：**隨著晶片密度（Gb）增加，伺服器的相對故障率上升**（圖上標註 "As memory capacity increases, system reliability reduces"）
* 該研究分析並建模了 Facebook 全伺服器群中發現的記憶體錯誤

#### 理解這些問題所需的測試設備
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4436543e-322b-4e76-8c1e-56d23f8c0088" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/577d4a3a-621d-47e4-be43-881dd57dd8f5" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4cb86715-9386-4abe-9d63-a23775504db7" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c16eb5b7-27ae-4095-bda1-059427c2461f" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/aa384a8c-fd54-4484-8cb1-12815b8696a9" />


* 用 **FPGA 為基礎的 DRAM 測試平台**：FPGA 板子加上溫度控制器與加熱器
  * SoftMC（Hassan et al., HPCA 2017，開源，已擴充支援 DDR4）
  * **DRAM Bender**（Olgun et al., TCAD 2023）：可精細控制 **DRAM 指令、時序參數（±1.5 ns）、溫度（±0.5°C）與電壓（±1 mV）**
  * 測試對象涵蓋 DDR3、DDR4、HBM2 晶片
* 以此完成的研究：Data retention（Liu et al., ISCA 2013）、Error mitigation for retention failures（Khan et al., SIGMETRICS 2014）、**RowHammer**（Kim et al., ISCA 2014）、Adaptive-Latency DRAM（Lee et al., HPCA 2015）、AVATAR（Qureshi et al., DSN 2015）

#### RowHammer 與安全
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/de316195-5e23-4b1a-8064-e6f2b1dd9267" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/1bcaf746-7219-44e8-847f-08a37fe1b526" />


* 發現：**在大多數 DRAM 晶片上，可以可預測地誘發錯誤**（不用存取受害資料本身就能翻轉位元，論文標題 *Flipping Bits in Memory Without Accessing Them*）
* 一個**簡單的硬體失效機制，可以造成廣泛的系統安全漏洞**
* 實際攻擊：Google Project Zero 的研究者利用 RowHammer 漏洞取得 kernel 權限（Seaborn, 2015），即「**可以接管一個原本安全的系統**」

#### 小結：記憶體對運算至關重要的面向
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/488d46cc-3ab9-4c24-8624-5d5aecd71853" />


效能、能耗、可靠性、安全與安全性、成本、外型尺寸（form factor）、服務品質與可預測性（QoS）、永續性。

---

### 記憶體基礎

#### 程式設計師的視角
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/769da5fb-2661-4489-9332-3388a90e707b" />


* 記憶體對程式設計師而言只有兩個動作：**Store 與 Load**

#### 抽象：虛擬記憶體 vs 實體記憶體
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/6772abb8-8af7-45d6-b476-1ffa0202ff26" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/005df5e4-4fc1-45b5-adbe-23c6afd54200" />


* 程式設計師看到的是**虛擬記憶體**，可以假設記憶體是「無限大」
* 現實中實體記憶體小得多；**系統（系統軟體 + 硬體合作）負責把虛擬位址對應到實體位址**，並對程式設計師透明地管理實體記憶體
* 優點：程式設計師不需要知道實體記憶體大小或親自管理，小記憶體看起來像大記憶體
* 缺點：系統軟體與架構更複雜，需要虛擬與實體位址空間之間的間接對應與映射
* 這是典型的**程式設計師 / (微)架構設計者取捨**
* 要自動管理小的實體記憶體，需要更大一層的儲存（backing store，即磁碟）；這堂課先忽略虛擬到實體的映射，只看實體記憶體系統

#### 理想記憶體（Ideal Memory）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/200e70c4-22a4-4e36-a352-b4081e7877f0" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/f04b6189-e3f8-4741-ad4e-4aec22aa985a" />


* **零存取時間（延遲）、無限容量、零成本、無限頻寬（支援多個存取平行進行）、零能耗**
* 整體的「理想主義」：指令供應（零延遲、無限容量、零成本、完美控制流）、pipeline（無 stall、完美資料流、零週期互連、足夠功能單元、零延遲運算）、資料供應（零延遲、無限容量、無限頻寬、零成本）
* 現實與理想的落差，正是後面記憶體階層設計要處理的問題

---

### 記憶體陣列（Memory Arrays）

#### 怎麼儲存資料
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/a8b5b197-4687-456d-bde6-1e9bf608b74c" />


| 技術 | 特性 |
|---|---|
| Flip-Flop / Latch | 很快，很貴（一個 bit 要幾十個電晶體） |
| SRAM（Static RAM） | 相對快，貴（一個 bit 要 6 個以上電晶體） |
| DRAM（Dynamic RAM） | 較慢；讀取與電荷洩漏會破壞內容，所以需要 refresh；因為有電容需要特殊製程；便宜（一個 bit 只要 1 個電晶體加 1 個電容） |
| 其他（Flash、硬碟、磁帶） | 慢很多，需要特殊製程，非揮發性，非常便宜 |

#### 陣列組織
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/de4114d6-690a-407a-89d0-bbc43ce323f9" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/96f48ac7-9977-4e23-af34-4ab29aba560e" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/267b3f28-5636-4680-acd3-f91a38de56f0" />


* 目標：有效率地儲存大量資料；組成有記憶體陣列（存資料）、位址選擇邏輯（選一列）、讀出電路
* **N 個位址 bit、M 個資料 bit 的陣列：2^N 列（depth，字數）x M 行（width，字寬）**，陣列大小 = `2^N x M`
* 每個唯一的 N-bit 位址，可讀寫一個 M-bit 的值；所有值都能存取，但一次只能存取 M 個 bit（這個限制讓組織更緊湊）


<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/ff292834-78fe-42d9-b7e4-107523f29006" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/9c015663-8917-4e43-9880-10d996b40295" />


* 例：2 位址 bit、3 資料 bit 的陣列 = 4 列 x 3 行（位址 10 的資料是 `100`）；`1024-word x 32-bit` 陣列有 10 個位址 bit、32 個資料 bit

#### Wordline 與 Bitline
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5b80f2da-c4ca-4a7f-86fc-4e139d67e688" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/5469d390-47ff-4b6c-8203-081ac7c7e892" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/4e791f20-3d6c-43b5-92fd-4ae112a334cd" />


* 同一行（column）的儲存節點接到同一條 **bitline**
* **位址解碼器**（例如 2:4 decoder）只啟用**一條 wordline**，該列的內容就出現在輸出端
* 存取由 **access transistor（當作開關）** 連接位元儲存與 bitline，由 wordline 控制；DRAM 與 SRAM 的 cell 結構不同（DRAM 為一個電晶體加電容，SRAM 較複雜）

#### 建立更大的記憶體
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/54aea26a-81d6-4baf-89be-313b1af5ff85" />


* 問題：**大 = 慢**
* 想法：**把記憶體切成較小的陣列，再把這些陣列連到輸入/輸出匯流排**，也就是大記憶體是階層式的陣列結構
* DRAM 的階層：**Channel → Rank → Bank → Subarray → Mat**

#### 通用原則：Interleaving（Banking）
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/dda70b1a-9b26-409a-b828-157c5686774b" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/237ce44b-2644-42ad-892f-eb919b063d86" />


* 問題：單一整塊大陣列存取慢，也無法同時處理多個存取
* 目標：降低存取延遲，並讓多個存取可以平行進行
* 想法：把整塊大陣列切成**多個可以獨立存取的 bank**（可在同一 cycle 或連續 cycle 存取）；每個 bank 比整個記憶體小，存取不同 bank 可以重疊
* **關鍵問題：如何把資料對應到不同 bank？（即如何跨 bank 交錯排列資料）**
* 回顧 Lecture 18 的 memory banking：各 bank 共用位址與資料匯流排，每 cycle 可開始並完成一次 bank 存取，只要 N 個存取都落在不同 bank 就能同時進行 N 個

#### 廣義記憶體結構
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/3104de32-02b9-4f04-a9d1-8cd2abe629cd" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/07e8de34-e918-44a3-8723-a81701f9b08b" />


* 結構：Memory Controller 透過 channel 連接多個 rank，每個 rank 有多個 bank，bank 內再分 row 與 column，一次取出一條 cache line
* 延伸研究：Subarray-level parallelism（Kim et al., ISCA 2012）、Decoupled DMA（Lee et al., PACT 2015）

#### 前沿：3D 堆疊記憶體與邏輯
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/cdbe1413-4a65-4261-bfcb-513b5f17a0be" />


* 例：**Hybrid Memory Cube**：多層記憶體堆疊在一層邏輯電路上；另有其他「真正 3D」技術開發中

---

### DRAM 子系統：由上往下看
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/d323cb3c-7c7e-4065-82c0-ab5f78a2cbec" />


階層（由大到小）：**Channel → DIMM → Rank → Chip → Bank → Row / Column**

#### Channel 與 DIMM
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/c62e27be-dc10-44a1-85f1-c85cf3967717" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/b5fb9438-f295-4641-952e-60ab1108949d" />
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/2f5fcc50-c76c-4397-94b4-312c9e2c4747" />


* 處理器透過多條 **memory channel** 連到記憶體；每條 channel 上接有 **DIMM（Dual in-line memory module，雙列直插記憶體模組）**

#### Rank
<img width="512" height="380" alt="image" src="https://github.com/user-attachments/assets/104e771e-aa62-41df-b77e-1dbef013521f" />


* DIMM 的**正面與背面**各是一個 rank：**Rank 0（正面）、Rank 1（背面）**
* **一個 rank = 8 顆晶片的集合**
* Channel 上的訊號：位址/命令（Addr/Cmd）、**晶片選擇（CS <0:1>）** 用來挑選要存取哪一個 rank、64-bit 資料匯流排（Data <0:63>）

#### Rank 內的晶片

* 一個 rank 的 8 顆晶片，**每顆晶片提供 8 個 bit**：Chip 0 提供 <0:7>、Chip 1 提供 <8:15>，一路到 Chip 7 提供 <56:63>，**合起來組成 64-bit 的資料 <0:63>**

#### 晶片內的 Bank

* 每顆晶片內有 **8 個 bank**（投影片圖），每個 bank 輸出 8 個 bit <0:7>，再經過多工器輸出到晶片的 <0:7>

#### Bank 內部

* 一個 bank 是一個二維陣列：投影片範例為 **32k 列（row 0 到 row 32k-1）**，**每列 2 kB**，每個 column 是 **1 B（8 bit）**
* 存取時，整列會先被讀進 **Row Buffer**，再從 row buffer 中依 column 選出 1 B 輸出

---

### 重點整理

* **Part A**：GPU 的 SIMT 讓 thread 可以走不同路徑，但同一個 warp 內的分歧會降低 SIMD 使用率；改善方式有 **動態 warp 形成/合併**（把同一個 PC 的 thread 重新組成滿的 warp）、**Large warps**、**Two-level warp scheduling**（避免所有 warp 同時卡在記憶體）。GPU 世代演進從 GTX 285 的 30 個 core、30,720 個 thread，到 V100 的 80 個 core 與 tensor core，再到 A100、H100、B200
* **Part B**：記憶體是整個系統的瓶頸，因為運算被資料卡住。記憶體同時決定**效能**（"It's the Memory, Stupid!"）、**能耗**（DRAM 存取約是整數加法的 6400 倍；大型 ML 模型超過 90% 的能耗在記憶體）、**可靠性**與**安全**（RowHammer）
* 記憶體本質是用「位址解碼器 + wordline/bitline 的陣列」組成；大記憶體因為慢，所以用 **階層式陣列 + banking/interleaving** 組織；DRAM 的實體階層是 **Channel、DIMM、Rank（8 顆晶片組成 64-bit）、Chip（8 個 bank）、Bank（列 x 行加 row buffer）**

---

[回目錄](#toc)

---
