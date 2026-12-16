# 專案 02：小網站健檢

## 目的
練習架設網站，以及連不上網站時，一步一步找出問題在哪裡。

## 用到的指令
- curl -I 網址：檢查是否能連上
- sudo ss -tulnp：檢查櫃台是否有運作
- sudo ufw status：檢查防火牆是否有運作
- python3 -m http.server 8080 --bind 127.0.0.1 &：運行網站
- ps aux | grep "python3"：用來找出 PID
- kill PID：停止運作

## 過程與結果
- 開店前：curl 得到 couldn't connect，關鍵字是 connect，所以是第 2 或第 3 關。再用sudo ss -tulnp 確認沒有找到8080運作的程式，用sudo ufw status 看到防火牆沒運作，所以卡在第 2 關。
- 開店後：多了 8080 那行，首頁 200，/abc 404
- 關店後：一樣變成 couldn't connect，卡在第二關

## 踩到的錯
- 把 update 跟 upgrade 搞混(原本以為upgrade是更新軟體清單，其實是更新軟體)
- status判斷
- 404是找不到這一頁

## 結論
先用 curl -I 看回應是什麼：
- 如果出現resolve → 卡在第 1 關，用 ping 查
- 如果出現 couldn't connect → 卡在第 2 或第 3 關，用 sudo ss -tulnp 和 sudo ufw status 查
- 如果出現 HTTP 數字 → 看數字顯示甚麼 200代表成功 404代表沒有這一頁 500代表伺服器內部出錯 4開頭是使用者問題 5是伺服器
問題
