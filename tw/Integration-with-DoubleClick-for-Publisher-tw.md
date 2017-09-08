# 開始

此章節將簡介如何在DoubleClick for Publisher（以下皆稱為DFP）上設定並使用VMFive Ads

- [取得範例程式碼](#get-your-sample-code)
- [如何使用DFP放送VMFive Ads廣告程式碼](#how-to-use-dfp-to-serve-vmfive-ads)
  - [建立廣告空間](#create-adunit)
  - [廣告放送](#deliver-vmfive-ads)


## 取得範例程式碼

請從 [VMFive Ads Universal Code](VMFive-Ads-Universal-Code) 中取得適用於DFP的範例程式碼 (若需要使用SafeFrame進行投放，請參考 [VMFive Ads Inline Code](VMFive-Ads-Inline-Code)，建議預設使用VMFive Ads Universal Code)

# 如何使用DFP放送VMFive Ads

## 建立廣告空間

1. 登入DFP並前往**廣告空間**

2. 點選新增廣告單元，並選擇廣告單元層級

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/adunit_1.png]]

3. 輸入**代號**（必須是唯一的），並填上其他需要的選填項目

4. 選擇DFP預設的大小，若沒有在預設大小列表上，可以使用輸入的方式客製化廣告單元大小（例如輸入100x100）

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/adunit_2.png]]

5. 點選**儲存**

6. 選擇建立的**廣告單元**，點選右側的產生**廣告代碼**

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/adunit_3.png]]

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/adunit_4.png]]

7. 依照需求選擇**啟用單一請求**或**收合空白的div**

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/adunit_5.png]]

8. 取得你的**GPT代碼**

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/adunit_6.png]]

## 放送VMFive Ads

1. 登入DFP並前往**廣告放送**

2. 從右側選擇訂單項目，並點選**新增訂單**

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_1.png]]

3. 輸入訂單**名稱**與選擇**廣告客戶**（若廣告客戶不存在，可使用**新增公司**來增加廣告客戶）

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_2.png]]

4. 向下進入**新增委刊項**區塊，輸入委刊項**名稱**

5. 選擇**廣告空間大小**（若不存在DFP預設大小上，可以使用直接輸入客製化大小，例如輸入100x100）

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_3.png]]

6. 選填其他項目

7. 向下進入放送設定，設定**類型**（建議使用standard或包板），**開始時間**，**結束時間**，**價格**等欄位。接著調整投放速度（建議使用**平均放送**），廣告素材顯示數量（建議使用**僅限一個**）。若需要其他細部設定，請閱讀DFP的參考資[建立委刊項](https://support.google.com/dfp_premium/answer/82236?hl=tw)或與VMFive技術支援聯繫。

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_4.png]]

8. 選擇投放的**廣告單元**
   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_5.png]]

9. **點選儲存**

10. 從左側功能欄選擇**廣告素材**，點擊**新增廣告素材**

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_6.png]]

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_7.png]]

11. 選擇**廣告客戶**，並且選擇**第三方**素材

    [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_8.png]]

    ​

    [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/creative_1.png]]

12. 設定**廣告素材名稱**，將**VMFive Ads廣告程式碼**置入**程式碼片段**

13. 確認**巨集插入成功**

    [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/creative_2.png]]

14. 選擇**指定廣告單元大小**（注意，儲存之後不得再修改）

15. 請根據以下狀況，選擇**放送到SafeFrame**的設定

    1. 使用VMFive Ads Universal Code，**請勿勾選放送到SafeFrame**
    2. 使用VMFive Ads Inline Code，**請勾選放送到SafeFrame**

16. 儲存後，進入**關聯**分頁，並點選**新增項目**

    [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_10.png]]

17. 選擇想要關聯的**訂單**或**委刊項**

    [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_11.png]]

    [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_12.png]]

18. 儲存

19. 回到對應的**訂單**，選擇**核准**（注意，有時委刊項在核准後會處在inactive狀態，需要手動啟動）

20. 等待30-60分鐘讓新建的訂單生效

