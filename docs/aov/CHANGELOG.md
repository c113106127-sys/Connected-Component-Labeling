## v6（2026-11-30）

檔案：[AOV_v6 資料夾](AOV_v6/)

1. 記憶體節點從 L0 移到各子圖裡，L0 只留下 start → frame → pass1 → Union-Find → Flatten → Pass2 → End 的流程。
   - 原因：每張子圖自己就看得出讀寫哪一塊記憶體，L0 只看流程，比較清楚。
2. 每張子圖都加上 start、end 節點。
   - 原因：跟 AOV 的畫法一致，每張圖都有起點和終點。

## v5（2026-11-17）

檔案：[AOV_v5 資料夾](AOV_v5/)

1. 修改node B 功能，設定標籤判斷規則。
   - 原因：v4 每個像素只寫一對等價對，若出現臨邊有三個不同標籤，會漏掉一組等價關係。
2. Node A、flatten、node G展開子節點。
 - 原因：將AOV展開到最底層。
3.共用記憶體的訊號依階段分開命名。
 - 原因：區分目前記憶體為哪個階段在使用。

## v4（2026-10-27）

檔案：[AOV_v4 資料夾](AOV_v4/)

1. 新增 Union-Find（E），放在 Pass1 和 Flatten 之間。Pass1 先寫 table[i] = i，等價對改存進 Pair List，不再直接寫等價表。Union-Find 一次讀一對，先找到兩邊的根，根不同才寫 table[大的根] = 小的根。
   - 原因：v3 每個像素直接寫一筆 table[大] = 小，會蓋掉舊值。舊的關係被蓋掉後，表裡就找不到了，同一個區塊會被拆成不同的標籤。
2. 時間全部固定：標籤最多 255 個（0 是背景），Pair List 最多 255 對，超過時分別設 label_ovf、pair_ovf。Union-Find 固定做 255 對，每對 257 cycle；Flatten 固定做 255 格，每格 2 cycle。
   - 原因：每個節點的 latency 不能隨影像內容改變，v3 的 Flatten 是 Label×2 clk，會跟著標籤數變。記憶體大小也要固定，所以標籤和等價對都設上限。
3. 記憶體畫成獨立的紅色節點。
   - 原因：能清楚看清哪個為記憶體節點。
4. D 改名 Pair Record：遇到新標籤時寫 t(lab_out) = lab_out；等價對寫進 Pair List，跟上一對相同就不寫。
   - 原因：新標籤要先指向自己，Union-Find 才找得到根；在 Pass1 順便寫，就不用另外初始化整張表。等價對先存起來，Pass1 每個像素還是 1 cycle。同一個物件的連續像素會一直送同一對，不擋的話 Pair List 很快就滿了。
5. Union-Find 拆成 E1–E4：E2、E3 分別用 port A、B 同時找兩個根，各固定查 255 次；E4 寫 t(大的根) = 小的根；k ≥ pair_cnt 的那幾對照常跑完時間，但不寫入。
   - 原因：Equivalence Table 是 dual-port，兩個根可以同時找。鏈最長 254 步，查 255 次一定會到根，不用判斷什麼時候停。k ≥ pair_cnt 的格子是上一張圖留下的舊資料。
6. Flatten：每一格先讀 t(i)，再讀 t(t(i))，然後用 port B 寫回位址 i，從 1 做到 255。
   - 原因：E4 讓每個標籤都指向不比自己大的標籤。從小做到大時，t(i) 那一格已經壓平過了，所以 t(t(i)) 一定是根。
7. Pass2：F、G、H 改成 G Final Label Lookup（Latency 2）和 H Final Label Write，最終標籤寫回 Label Memory 的同一個位址。
   - 原因：F 這個代號改給 Flatten 用了。原地寫回，就不用再多一塊 640×480 的記憶體存最終標籤。

## v3（2026-10-13）

![AOV v3](AOV_v3/AOV_v3.png)

1. pass1、pass2 改成串流管線：pass1 從 640×480×5 → 640×480 + 2 clk，pass2 從 640×480×3 → 640×480 + 2 clk。
   - 原因：v2 假設一個像素做完所有節點，才換下一個像素。做成管線後每個 clk 進一個像素，總時間只比像素數多出管線那幾拍。
2. 刪除 Pixel data 節點，Line Buffer 改成 A。
   - 原因：Pixel data 輸出的 pixel_x、pixel_y 沒有節點用到，Current_pixel 就是輸入的 Binary pixel。這個節點只是多佔 1 clk。
3. Label Memory（C）和 Label Equivalence Relationship（D）改成平行，都接在 B 後面。
   - 原因：D 只用到 B 的輸出，不必等 Label Memory 寫完，每個像素少 1 clk。
4. 補上標籤的來源：B 把暫時標籤存進 buff_left，C 把暫時標籤寫進 Line Buffer。
   - 原因：v2 的 Left label 和 Line Buffer 輸出的上方三個 label 都沒有來源。
5. pass2 改成 F Label Memory Read → G Label Resolve → H Final Label Write，每個節點 1 clk。
   - 原因：v2 的 H 在 2 clk 裡做查表和寫出兩件事，拆開後一個節點只做一件事。
6. Flatten：MaxLabel clk → Label×2 clk，代號統一成 E。
   - 原因：壓平一個標籤要讀兩次等價表，先讀 t(i)，再讀 t(t(i))。

## v2（2026-09-29）

![AOV v2](AOV_v2/AOV_v2.png)

1. 改成 two-pass（pass1 → flatten → pass2），pass1、pass2 各重複執行 640×480 次。
   - 原因：v1 沒存每個像素的暫時標籤。要先掃完整張圖、把等價關係合併好，第二次掃描才能換成最終標籤。
2. 新增 Label Memory：pass1 的 D 寫入暫時標籤，pass2 的 G 讀出。
   - 原因：暫時標籤要有地方存，pass2 才讀得到。
3. 新增 A Pixel data，輸出 Current_pixel、pixel_x、pixel_y。
   - 原因：v1 的 Current pixel 沒有來源。
4. 4-connectivity → 8-connectivity：Line Buffer 改成輸出上、左上、右上三個 label。
   - 原因：用 4-connectivity，只在斜角相連的像素會被分成兩個物件。
5. 合併從 pass1 移到 flatten：E 只建立等價關係（1 clk），flatten 負責壓平等價表（MaxLabel clk）。
   - 原因：v1 在掃描時合併，要 1~N clk，時間不固定，掃描得停下來等。
6. Label Resolve 改成每個像素 2 clk。
   - 原因：等價表已經壓平，每個像素查一次就拿到最終標籤。

## v1（日期）(2026-09-21)

![AOV v1](AOV_v1/AOV_v1.png)

 -初版草稿，概念還不完整
- 內容：單一流程 start → A → B → C → D → end，4-connectivity

