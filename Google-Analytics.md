[Google Search Console](https://www.google.com/webmasters/tools/home?hl=zh-tw) 使用Search Console 監控貴網站的Google 搜尋結果資料。


[Measurement Protocol](https://developers.google.com/analytics/devguides/collection/protocol/v1/?hl=zh-cn) php-ga   
:rocket: [php-UA.php](https://gist.github.com/walkergv/9844637)  

Course
===
[Google Analytics Conversion University](https://www.youtube.com/playlist?list=PL7A3D1AADD1119303)  
[Google Analytics Academy ](https://analyticsacademy.withgoogle.com/)  
[Google Analytics for Udemy – Unofficial](https://www.udemy.com/unofficial-google-analytics-for-udemy)  
[用 Google 試算表上的 GA 外掛程式跑出名符其實的自訂報表](http://ga.awoo.com.tw/google-sheets-add-on/)  

Notes
===
[Google 試算表自動跑 Google Analytics 分析圖表教學](http://www.playpcesor.com/2015/01/google-sheets-google-analytics.html)  
[所有網站管理者應該知道的六個Google Analytics技巧](http://www.arno.tw/6-advanced-google-analytics-tricks-site-owners-know/)


[使用Tag Assistant幫您驗證GA追蹤碼是否正確安裝。](http://www.astralweb.com.tw/tag-assigent-verify-your-ga-measurement-setup-with-tag-assistant/)  

[事件跟踪](https://developers.google.com/analytics/devguides/collection/analyticsjs/events?hl=zh-cn)  
[Event Tracking in Google Analytics – Complete Guide](https://www.optimizesmart.com/event-tracking-guide-google-analytics-simplified-version/)  
[Google Analytics universal 通用版 事件 Event Tracking 進階教學](http://www.9i543.com/14795/analytics)  


[如何追蹤站外連結的事件點擊次數？](http://www.astralweb.com.tw/google-analytics-tracking-code/)  
> if you use ga.js ("traditional" asynchronous code) you have to use _gaq.push. If you use analytics.js you need to use ga send.

[Adding analytics.js to Your Site](https://developers.google.com/analytics/devguides/collection/analyticsjs/)  
[Complete Web Upgrade: ga.js / dc.js to analytics.js](https://developers.google.com/analytics/devguides/collection/upgrade/reference/gajs-analyticsjs)  

```
<a href="https://www.youtube.com/verify" target="_blank" onClick="ga('send', 'event', 'Link', 'Click', 'youtube verify');">通過驗證</a>   

<a href="https://www.youtube.com/verify" target="_blank" onClick="_gaq.push(['_trackEvent', 'Link', 'Click', 'youtube verify', 10, false]);">通過驗證</a>  
```
[tracking href click with angular.js and google analytics](http://stackoverflow.com/questions/29659586/tracking-href-click-with-angular-js-and-google-analytics)  

[Google Tag Manager 標記管理工具](http://www.9i543.com/22242/analytics)
===

> Google Tag Manager是標記管理系統，常被用來設定Google Analytics的網頁事件追蹤

Udemy  [Google Tag Manager for Beginners](https://www.udemy.com/google-tag-manager-for-beginners)  
[[Google Tag Manager教學]Event事件追蹤-分析網站連結點擊量](https://www.williamformosa.com/google-analytics-event/)  

1. [觸發條件] 建立  click   
2. [代碼] 建立 類型GA分析 觸發條件 指定click  
`element text 代表連結裡面的文字 <a href="" title="" id="" class="" >text</a>`

QA
===
[跳出率](http://www.yesharris.com/google-analytics-bounce-rate/)  


Angular
===
`controller('AppCtrl', ['$scope', '$window',`
```
$window.ga('send', 'event', 'Login', 'click', 'Google Login');
```



廣告參數 UTM
===
[如何標註廣告流量](https://www.365shop.com.tw/news_view.php?id=31379)  

adv
===
[自訂維度－讓 GA 分析增加更多可能](https://blog.dcplus.com.tw/marketing-knowledge/optimizer/71382)  
[如何在wordpress網站使用自訂維度進一步分析您的網站](http://www.astralweb.com.tw/set-up-custom-dimensions-in-wordpress/)  
[如何檢視Google分析自訂維度的報表資料](http://www.astralweb.com.tw/how-to-access-custom-dimensions-in-google-analytics/)  

Others
===
Heatmap

[Hotjar](https://www.hotjar.com/‎)    
ptengine