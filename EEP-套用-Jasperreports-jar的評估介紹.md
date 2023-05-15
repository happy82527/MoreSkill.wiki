目前工具的處理做法
1. EEP iTable。
2. 先前替悟空引入的iReport報表的作法。
3. 處理上的作業和評估等。

嘗試處理以下作法：
1. 存在IKVM打包問題，IKVM更新仍存在jar轉dll上bug(涉及source版本不同、缺少重點dll 或 jar，和衝突發生)，需暫緩整合至EEP。
2. 存在jasperreport jar library轉.dll風險導致後續執行產製檔案等失敗因素。
3. 由上述1.評估後，考量需另外件製一套spring boot web serveice，此系統可被動接收，由EEP發起Server request及params，透過json另開window.open或採用axious非同步傳遞相關資訊。

spring boot quick start 主要框架 及 環境需求
1. 報表產製所需logic，及相關Template from Jasperreports (ex. *.jrxml、*.jasper)。
2. class 打包由Maven Project 獨立自動化產生。