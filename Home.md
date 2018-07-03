Welcome to the IdouziContacts wiki!
(function(win,doc) {
 var s = doc.createElement('script'),
 h = doc.getElementsByTagName('head')[0];
 
 win.idouzi_sdk_config = {
 deployId: ['6qmgu04a87g5n57s0fe0qemdol'], // 广告位ID
 ad_local: ['ad1'], // 放置广告的的位置的ID
 size: [100, 200] // 广告的大小 w h
 };
 
 s.charset='utf-8';
 s.async=true;
 s.src="http://ad.idouzi.com/js/js-sdk.js";
 h.insertBefore(s,h.firstChild);
 })(window,document)