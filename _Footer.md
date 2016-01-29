`<html class=""><!--<![endif]--><head>
<meta content="text/html;charset=UTF-8" http-equiv="Content-Type">
<meta content="chrome=1" http-equiv="X-UA-Compatible">
<script type="text/javascript" src="https://bam.nr-data.net/1/1427caba13?a=202988&amp;v=852.a36f0fd&amp;to=d1xWFUEKXFhQQUpWUlhfXRNKSkNcWkQ%3D&amp;ap=1389&amp;be=1993&amp;fe=1858&amp;dc=945&amp;f=%5B%22err%22,%22xhr%22%5D&amp;perf=%7B%22timing%22:%7B%22of%22:1454077361590,%22n%22:0,%22dl%22:1948,%22di%22:2938,%22ds%22:2938,%22de%22:3751,%22dc%22:3850,%22l%22:3850,%22le%22:3852,%22f%22:0,%22dn%22:4,%22dne%22:33,%22c%22:33,%22ce%22:423,%22s%22:123,%22rq%22:423,%22rp%22:1926,%22rpe%22:1928%7D,%22navigation%22:%7B%7D%7D&amp;jsonp=NREUM.setToken"></script><script src="https://js-agent.newrelic.com/nr-852.min.js"></script><script type="text/javascript">window.NREUM||(NREUM={});NREUM.info={"beacon":"bam.nr-data.net","errorBeacon":"bam.nr-data.net","licenseKey":"1427caba13","applicationID":"202988","transactionName":"d1xWFUEKXFhQQUpWUlhfXRNKSkNcWkQ=","queueTime":0,"applicationTime":1389,"ttGuid":"","agentToken":null,"agent":""}</script>
<script type="text/javascript">(window.NREUM||(NREUM={})).loader_config={xpid:"UA8GWF5ACgMCXVla"};window.NREUM||(NREUM={}),__nr_require=function(t,e,n){function r(n){if(!e[n]){var o=e[n]={exports:{}};t[n][0].call(o.exports,function(e){var o=t[n][1][e];return r(o||e)},o,o.exports)}return e[n].exports}if("function"==typeof __nr_require)return __nr_require;for(var o=0;o<n.length;o++)r(n[o]);return r}({QJf3ax:[function(t,e){function n(){}function r(t){function e(t){return t&&t instanceof n?t:t?a(t,i,o):o()}function s(n,r,o){t&&t(n,r,o);for(var i=e(o),a=f(n),s=a.length,c=0;s>c;c++)a[c].apply(i,r);return i}function c(t,e){d[t]=f(t).concat(e)}function f(t){return d[t]||[]}function u(){return r(s)}var d={};return{on:c,emit:s,create:u,listeners:f,context:e,_events:d}}function o(){return new n}var i="nr@context",a=t("gos");e.exports=r()},{gos:"7eSDFh"}],ee:[function(t,e){e.exports=t("QJf3ax")},{}],3:[function(t){function e(t){try{i.console&&console.log(t)}catch(e){}}var n,r=t("ee"),o=t(1),i={};try{n=localStorage.getItem("__nr_flags").split(","),console&&"function"==typeof console.log&&(i.console=!0,-1!==n.indexOf("dev")&&(i.dev=!0),-1!==n.indexOf("nr_dev")&&(i.nrDev=!0))}catch(a){}i.nrDev&&r.on("internal-error",function(t){e(t.stack)}),i.dev&&r.on("fn-err",function(t,n,r){e(r.stack)}),i.dev&&(e("NR AGENT IN DEVELOPMENT MODE"),e("flags: "+o(i,function(t){return t}).join(", ")))},{1:21,ee:"QJf3ax"}],4:[function(t){function e(t,e,n,i,a){try{f?f-=1:r("err",[a||new UncaughtException(t,e,n)])}catch(c){try{r("ierr",[c,(new Date).getTime(),!0])}catch(u){}}return"function"==typeof s?s.apply(this,o(arguments)):!1}function UncaughtException(t,e,n){this.message=t||"Uncaught error with no additional information",this.sourceURL=e,this.line=n}function n(t){r("err",[t,(new Date).getTime()])}var r=t("handle"),o=t(6),i=t("ee"),a=t("loader"),s=window.onerror,c=!1,f=0;a.features.err=!0,t(3),window.onerror=e;try{throw new Error}catch(u){"stack"in u&&(t(4),t(5),"addEventListener"in window&&t(1),a.xhrWrappable&&t(2),c=!0)}i.on("fn-start",function(){c&&(f+=1)}),i.on("fn-err",function(t,e,r){c&&(this.thrown=!0,n(r))}),i.on("fn-end",function(){c&&!this.thrown&&f>0&&(f-=1)}),i.on("internal-error",function(t){r("ierr",[t,(new Date).getTime(),!0])})},{1:5,2:8,3:3,4:7,5:6,6:22,ee:"QJf3ax",handle:"D5DuLP",loader:"G9z0Bl"}],5:[function(t,e){function n(t){for(var e=t;e&&!e.hasOwnProperty("addEventListener");)e=Object.getPrototypeOf(e);e&&r(e)}function r(t){a.inPlace(t,["addEventListener","removeEventListener"],"-",o)}function o(t){return t[1]}var i=t("ee").create(),a=t(1)(i),s=t("gos");e.exports=i,r(window),"getPrototypeOf"in Object?(n(document),n(XMLHttpRequest.prototype)):XMLHttpRequest.prototype.hasOwnProperty("addEventListener")&&r(XMLHttpRequest.prototype),i.on("addEventListener-start",function(t){if(t[1]){var e=t[1];if("function"==typeof e){var n=s(e,"nr@wrapped",function(){return a(e,"fn-",null,e.name||"anonymous")});this.wrapped=t[1]=n}else"function"==typeof e.handleEvent&&a.inPlace(e,["handleEvent"],"fn-")}}),i.on("removeEventListener-start",function(t){var e=this.wrapped;e&&(t[1]=e)})},{1:23,ee:"QJf3ax",gos:"7eSDFh"}],6:[function(t,e){var n=t("ee").create(),r=t(1)(n);e.exports=n,r.inPlace(window,["requestAnimationFrame","mozRequestAnimationFrame","webkitRequestAnimationFrame","msRequestAnimationFrame"],"raf-"),n.on("raf-start",function(t){t[0]=r(t[0],"fn-")})},{1:23,ee:"QJf3ax"}],7:[function(t,e){function n(t,e,n){t[0]=i(t[0],"fn-",null,n)}function r(t,e,n){this.method=n,this.timerDuration="number"==typeof t[1]?t[1]:0,t[0]=i(t[0],"fn-",this,n)}var o=t("ee").create(),i=t(1)(o);e.exports=o,i.inPlace(window,["setTimeout","setImmediate"],"setTimer-"),i.inPlace(window,["setInterval"],"setInterval-"),i.inPlace(window,["clearTimeout","clearImmediate"],"clearTimeout-"),o.on("setInterval-start",n),o.on("setTimer-start",r)},{1:23,ee:"QJf3ax"}],8:[function(t,e){function n(){f.inPlace(this,l,"fn-",o)}function r(t,e){f.inPlace(e,["onreadystatechange"],"fn-",o)}function o(t,e){return e}function i(t,e){for(var n in t)e[n]=t[n];return e}var a=t("ee").create(),s=t(1),c=t(2),f=c(a),u=c(s),d=window.XMLHttpRequest,l=["onload","onerror","onabort","onloadstart","onloadend","onprogress","ontimeout"];e.exports=a,window.XMLHttpRequest=function(t){var e=new d(t);try{a.emit("new-xhr",[e],e),e.hasOwnProperty("addEventListener")&&u.inPlace(e,["addEventListener","removeEventListener"],"-",o),e.addEventListener("readystatechange",n,!1)}catch(r){try{a.emit("internal-error",[r])}catch(i){}}return e},i(d,XMLHttpRequest),XMLHttpRequest.prototype=d.prototype,f.inPlace(XMLHttpRequest.prototype,["open","send"],"-xhr-",o),a.on("send-xhr-start",r),a.on("open-xhr-start",r)},{1:5,2:23,ee:"QJf3ax"}],9:[function(t){function e(t){var e=this.params,r=this.metrics;if(!this.ended){this.ended=!0;for(var o=0;u>o;o++)t.removeEventListener(f[o],this.listener,!1);if(!e.aborted){if(r.duration=(new Date).getTime()-this.startTime,4===t.readyState){e.status=t.status;var i=this.lastSize||n(t);if(i&&(r.rxSize=i),this.sameOrigin){var s=t.getResponseHeader("X-NewRelic-App-Data");s&&(e.cat=s.split(", ").pop())}}else e.status=0;r.cbTime=this.cbTime,c.emit("xhr-done",[t],t),a("xhr",[e,r,this.startTime])}}}function n(t){var e=t.responseType,n="arraybuffer"===e||"blob"===e||"json"===e?t.response:t.responseText;return r(n)}function r(t){if("string"==typeof t&&t.length)return t.length;if("object"!=typeof t)return void 0;if("undefined"!=typeof ArrayBuffer&&t instanceof ArrayBuffer&&t.byteLength)return t.byteLength;if("undefined"!=typeof Blob&&t instanceof Blob&&t.size)return t.size;if("undefined"!=typeof FormData&&t instanceof FormData)return void 0;try{return JSON.stringify(t).length}catch(e){return void 0}}function o(t,e){var n=s(e),r=t.params;r.host=n.hostname+":"+n.port,r.pathname=n.pathname,t.sameOrigin=n.sameOrigin}var i=t("loader");if(i.xhrWrappable){var a=t("handle"),s=t(2),c=t("ee"),f=["load","error","abort","timeout"],u=f.length,d=t(1),l=t(3),p=window.XMLHttpRequest;i.features.xhr=!0,t(5),t(4),c.on("new-xhr",function(t){var n=this;n.totalCbs=0,n.called=0,n.cbTime=0,n.end=e,n.ended=!1,n.xhrGuids={},n.lastSize=0,l&&(l>34||10>l)||window.opera||t.addEventListener("progress",function(t){n.lastSize=t.loaded},!1)}),c.on("open-xhr-start",function(t){this.params={method:t[0]},o(this,t[1]),this.metrics={}}),c.on("open-xhr-end",function(t,e){"loader_config"in NREUM&&"xpid"in NREUM.loader_config&&this.sameOrigin&&e.setRequestHeader("X-NewRelic-ID",NREUM.loader_config.xpid)}),c.on("send-xhr-start",function(t,e){var n=this.metrics,o=t[0],i=this;if(n&&o){var a=r(o);a&&(n.txSize=a)}this.startTime=(new Date).getTime(),this.listener=function(t){try{"abort"===t.type&&(i.params.aborted=!0),("load"!==t.type||i.called===i.totalCbs&&(i.onloadCalled||"function"!=typeof e.onload))&&i.end(e)}catch(n){try{c.emit("internal-error",[n])}catch(r){}}};for(var s=0;u>s;s++)e.addEventListener(f[s],this.listener,!1)}),c.on("xhr-cb-time",function(t,e,n){this.cbTime+=t,e?this.onloadCalled=!0:this.called+=1,this.called!==this.totalCbs||!this.onloadCalled&&"function"==typeof n.onload||this.end(n)}),c.on("xhr-load-added",function(t,e){var n=""+d(t)+!!e;this.xhrGuids&&!this.xhrGuids[n]&&(this.xhrGuids[n]=!0,this.totalCbs+=1)}),c.on("xhr-load-removed",function(t,e){var n=""+d(t)+!!e;this.xhrGuids&&this.xhrGuids[n]&&(delete this.xhrGuids[n],this.totalCbs-=1)}),c.on("addEventListener-end",function(t,e){e instanceof p&&"load"===t[0]&&c.emit("xhr-load-added",[t[1],t[2]],e)}),c.on("removeEventListener-end",function(t,e){e instanceof p&&"load"===t[0]&&c.emit("xhr-load-removed",[t[1],t[2]],e)}),c.on("fn-start",function(t,e,n){e instanceof p&&("onload"===n&&(this.onload=!0),("load"===(t[0]&&t[0].type)||this.onload)&&(this.xhrCbStart=(new Date).getTime()))}),c.on("fn-end",function(t,e){this.xhrCbStart&&c.emit("xhr-cb-time",[(new Date).getTime()-this.xhrCbStart,this.onload,e],e)})}},{1:"XL7HBI",2:10,3:12,4:8,5:5,ee:"QJf3ax",handle:"D5DuLP",loader:"G9z0Bl"}],10:[function(t,e){e.exports=function(t){var e=document.createElement("a"),n=window.location,r={};e.href=t,r.port=e.port;var o=e.href.split("://");!r.port&&o[1]&&(r.port=o[1].split("/")[0].split("@").pop().split(":")[1]),r.port&&"0"!==r.port||(r.port="https"===o[0]?"443":"80"),r.hostname=e.hostname||n.hostname,r.pathname=e.pathname,r.protocol=o[0],"/"!==r.pathname.charAt(0)&&(r.pathname="/"+r.pathname);var i=!e.protocol||":"===e.protocol||e.protocol===n.protocol,a=e.hostname===document.domain&&e.port===n.port;return r.sameOrigin=i&&(!e.hostname||a),r}},{}],11:[function(t,e){function n(t){return function(){r(t,[(new Date).getTime()].concat(i(arguments)))}}var r=t("handle"),o=t(1),i=t(2);"undefined"==typeof window.newrelic&&(newrelic=window.NREUM);var a=["setPageViewName","addPageAction","setCustomAttribute","finished","addToTrace","inlineHit","noticeError"];o(a,function(t,e){window.NREUM[e]=n("api-"+e)}),e.exports=window.NREUM},{1:21,2:22,handle:"D5DuLP"}],12:[function(t,e){var n=0,r=navigator.userAgent.match(/Firefox[\/\s](\d+\.\d+)/);r&&(n=+r[1]),e.exports=n},{}],gos:[function(t,e){e.exports=t("7eSDFh")},{}],"7eSDFh":[function(t,e){function n(t,e,n){if(r.call(t,e))return t[e];var o=n();if(Object.defineProperty&&Object.keys)try{return Object.defineProperty(t,e,{value:o,writable:!0,enumerable:!1}),o}catch(i){}return t[e]=o,o}var r=Object.prototype.hasOwnProperty;e.exports=n},{}],D5DuLP:[function(t,e){function n(t,e,n){return r.listeners(t).length?r.emit(t,e,n):void(r.q&&(r.q[t]||(r.q[t]=[]),r.q[t].push(e)))}var r=t("ee").create();e.exports=n,n.ee=r,r.q={}},{ee:"QJf3ax"}],handle:[function(t,e){e.exports=t("D5DuLP")},{}],XL7HBI:[function(t,e){function n(t){var e=typeof t;return!t||"object"!==e&&"function"!==e?-1:t===window?0:i(t,o,function(){return r++})}var r=1,o="nr@id",i=t("gos");e.exports=n},{gos:"7eSDFh"}],id:[function(t,e){e.exports=t("XL7HBI")},{}],G9z0Bl:[function(t,e){function n(){if(!h++){var t=p.info=NREUM.info,e=f.getElementsByTagName("script")[0];if(t&&t.licenseKey&&t.applicationID&&e){s(d,function(e,n){t[e]||(t[e]=n)});var n="https"===u.split(":")[0]||t.sslForHttp;p.proto=n?"https://":"http://",a("mark",["onload",i()]);var r=f.createElement("script");r.src=p.proto+t.agent,e.parentNode.insertBefore(r,e)}}}function r(){"complete"===f.readyState&&o()}function o(){a("mark",["domContent",i()])}function i(){return(new Date).getTime()}var a=t("handle"),s=t(1),c=window,f=c.document;t(2);var u=(""+location).split("?")[0],d={beacon:"bam.nr-data.net",errorBeacon:"bam.nr-data.net",agent:"js-agent.newrelic.com/nr-852.min.js"},l=window.XMLHttpRequest&&XMLHttpRequest.prototype&&XMLHttpRequest.prototype.addEventListener&&!/CriOS/.test(navigator.userAgent),p=e.exports={offset:i(),origin:u,features:{},xhrWrappable:l};f.addEventListener?(f.addEventListener("DOMContentLoaded",o,!1),c.addEventListener("load",n,!1)):(f.attachEvent("onreadystatechange",r),c.attachEvent("onload",n)),a("mark",["firstbyte",i()]);var h=0},{1:21,2:11,handle:"D5DuLP"}],loader:[function(t,e){e.exports=t("G9z0Bl")},{}],21:[function(t,e){function n(t,e){var n=[],o="",i=0;for(o in t)r.call(t,o)&&(n[i]=e(o,t[o]),i+=1);return n}var r=Object.prototype.hasOwnProperty;e.exports=n},{}],22:[function(t,e){function n(t,e,n){e||(e=0),"undefined"==typeof n&&(n=t?t.length:0);for(var r=-1,o=n-e||0,i=Array(0>o?0:o);++r<o;)i[r]=t[e+r];return i}e.exports=n},{}],23:[function(t,e){function n(t){return!(t&&"function"==typeof t&&t.apply&&!t[i])}var r=t("ee"),o=t(1),i="nr@original",a=Object.prototype.hasOwnProperty,s=!1;e.exports=function(t){function e(t,e,r,a){function nrWrapper(){var n,i,s,c;try{i=this,n=o(arguments),s="function"==typeof r?r(n,i):r||{}}catch(u){d([u,"",[n,i,a],s])}f(e+"start",[n,i,a],s);try{return c=t.apply(i,n)}catch(l){throw f(e+"err",[n,i,l],s),l}finally{f(e+"end",[n,i,c],s)}}return n(t)?t:(e||(e=""),nrWrapper[i]=t,u(t,nrWrapper),nrWrapper)}function c(t,r,o,i){o||(o="");var a,s,c,f="-"===o.charAt(0);for(c=0;c<r.length;c++)s=r[c],a=t[s],n(a)||(t[s]=e(a,f?s+o:o,i,s))}function f(e,n,r){if(!s){s=!0;try{t.emit(e,n,r)}catch(o){d([o,e,n,r])}s=!1}}function u(t,e){if(Object.defineProperty&&Object.keys)try{var n=Object.keys(t);return n.forEach(function(n){Object.defineProperty(e,n,{get:function(){return t[n]},set:function(e){return t[n]=e,e}})}),e}catch(r){d([r])}for(var o in t)a.call(t,o)&&(e[o]=t[o]);return e}function d(e){try{t.emit("internal-error",e)}catch(n){}}return t||(t=r),e.inPlace=c,e.flag=i,e}},{1:22,ee:"QJf3ax"}]},{},["G9z0Bl",4,9]);</script>

<link href="//d1099yxbcpf3k9.cloudfront.net/assets/favicon-34a108a659ff32df4f26333556de486d.png" rel="icon" type="image/png">
<link href="/favicon.ico" rel="shortcut icon" type="image/x-icon">
<style>
  @import url(//fonts.googleapis.com/css?family=Lato:400,700|Droid+Sans:400,700|Droid+Sans+Mono|VT323&subset=latin&v2);
  @import url(//netdna.bootstrapcdn.com/font-awesome/3.2.1/css/font-awesome.min.css);@import url(/assets/font-awesome-social.css);
</style>
<link href="//d1099yxbcpf3k9.cloudfront.net/assets/application-5895e9bd90eea08ec07e57e0e6a44178.css" media="screen, projection" rel="stylesheet" type="text/css">


<script src="//d1099yxbcpf3k9.cloudfront.net/assets/firebug/firebugx-65656be422df7d1b93f673d42886e927.js" type="text/javascript"></script>
<script src="//ajax.googleapis.com/ajax/libs/jquery/1.7.2/jquery.min.js"></script>
<script>window.jQuery || document.write("\x3Cscript src='/assets/jquery.min.js'>\x3C/script>")</script>
<script src="//d1099yxbcpf3k9.cloudfront.net/assets/application-7618787c3fb7e2b254e11c4e26a0d3e7.js" type="text/javascript"></script>

<meta content="authenticity_token" name="csrf-param">
<meta content="FvnSoLNIatl6i4W3nMjBQMOBSHq9xU838Og923uMSe4=" name="csrf-token">

<script>
  window._token = 'FvnSoLNIatl6i4W3nMjBQMOBSHq9xU838Og923uMSe4=';
</script>
<title>

RedFlag OS OpenSUSE 13.2

– SUSE Gallery
</title>
</head>

<body class="gallery_show">
<div class="shade" href="#" id="modal-shadow"></div>
<div id="login">
<!-- layouts/_modal_login -->
<script src="//d1099yxbcpf3k9.cloudfront.net/assets/signin-ccc5cd89c9224279aaff36838ab36fa7.js" type="text/javascript"></script>
<script>
  
</script>
<div id="signinform-wrap">
<div id="signinform">
<div class="container-16 clearfix centered" id="signin-top">
<div id="signin-busy" style="display: none;">
<h2 class="busy">Starting sign in process...</h2>
<div class="tip">
<p>
We're contacting <span id="provider">your OpenID provider</span>.
<br>
(This may take a few moments.)
</p>
</div>
</div>
<div class="prefix-3 grid-10 suffix-3" id="signin-form">
<a href="#" id="close-login-modal"></a>
<h2 class="title">Sign in or create an account</h2>
<div class="row pad-bottom-4 tip">

</div>
<div class="signin-form clearfix" id="OIDotherNew">
<span class="block oidnovell">
<a id="OIDnovell" rel="https://secure-www.novell.com/openid/user">Novell</a>
</span>
<span class="block oidgoogle">
<a data-form-action="https://susestudio.com/auth/google_oauth2" data-form-base-action="https://susestudio.com/auth/google_oauth2" id="OIDgoogle">Google</a>
</span>
<span class="block oidyahoo">
<a id="OIDyahoo" rel="http://me.yahoo.com/">Yahoo!</a>
</span>
<span class="block oidtwitter">
<a data-form-action="https://susestudio.com/auth/twitter" data-form-base-action="https://susestudio.com/auth/twitter" id="OAtwitter">twitter</a>
</span>
<span class="block oidfacebook">
<a data-form-action="https://susestudio.com/auth/facebook" data-form-base-action="https://susestudio.com/auth/facebook" id="OAfacebook">facebook</a>
</span>
<span class="block oid_openid">
<a id="OIDcustom">OpenID</a>
</span>
</div>
<form accept-charset="UTF-8" action="https://susestudio.com/auth/open_id" class="" id="OIDform" method="post"><div style="margin:0;padding:0;display:inline"><input name="utf8" type="hidden" value="✓"><input name="authenticity_token" type="hidden" value="FvnSoLNIatl6i4W3nMjBQMOBSHq9xU838Og923uMSe4="></div><input id="login-form-type" name="type" type="hidden" value="">
<div class="signin-form hidden" id="signin-openid">
<div class="row">
<label class="spacer open-id-field-label" for="openid-custom" style="min-width: 15px;">
Your OpenID:
</label>
<input class="form-text text-half-left" id="openid-custom" name="openid-custom" size="30" type="text" value="">
<input id="openid_url" name="openid_url" size="30" type="hidden" value="">
<input class="primary button-half-right form-button" id="OIDsubmit" name="signin" type="submit" value="Sign in">
</div>
<div class="row" id="msg-email-wrap">
<div class="message warning hidden" id="msg-email">
<p><strong>Please note</strong>:
This form is <strong>for OpenIDs only</strong>, <strong><em>not</em> email addresses</strong>. You can click a logo above to sign in using (or to create and use) an account with Novell, Google (using a Gmail or Google Mail account), or Yahoo! (using a Yahoo! Mail or Flickr account).
</p>
<p>Otherwise, please use an OpenID account in this form.</p>
</div>
</div>
</div>
</form>

<div id="create-account">
<!-- /%h2= _("Create an account") -->
<p class="no-account">Can't use any of the above? Get an account below to access this site</p>
<span class="create_wrap">
<a class="create_button" href="https://secure-www.novell.com/selfreg/jsp/createAccount.jsp" id="create-novell">Create new <strong>Novell</strong> account...</a>
</span>
<span class="create_wrap">
<a class="create_button" href="http://openid.net/get-an-openid/" id="create-openid">Get an <strong>OpenID</strong>...</a>
</span>
</div>
</div>
</div>

</div>
</div>

</div>
<div id="offline-mode-warning">
<h3>WARNING: Your browser is in offline mode!</h3>
<p>Your browser is in offline mode and cannot browse the web.</p>
<p>Solution: Uncheck &amp;quot;Work Offline&amp;quot; in the File menu, then try again by reloading the page.</p>
</div>
<div id="guru-meditation" onmouseout="$(this).children('a').hide()" onmouseover="$(this).children('a').show()">
<a class="icon close" onclick="$(this).parent().hide()" style="display:none">close</a>
<div onclick="$(this).next().toggle()">
<pre id="guru-meditation-message"></pre>
</div>
<pre id="guru-meditation-backtrace">"</pre>
</div>
<div id="page">
<div id="header">
<div id="topbar">
<a href="/browse" id="logo-header"><img alt="Logo-header" src="//d1099yxbcpf3k9.cloudfront.net/assets/common/logo-header-d6ee09f2a30840acf17eb200a846d9ae.png"></a>
<span id="userbar">
<span class="help"><a href="/help" id="link-help" target="_blank">Help</a></span>
<a id="pageup" style="display: none;">Back to top</a>
<span class="actions">
<span class="user-signin">
<a href="/#login">
Create account
<span class="separator">/</span>
Sign in
</a>
</span>
</span>
</span>



</div>
</div>

<div id="content">
<link href="//d1099yxbcpf3k9.cloudfront.net/assets/gallery-f00c6d320b1b855eec303add8fd5d2f6.css" media="screen" rel="stylesheet" type="text/css">
<script src="//d1099yxbcpf3k9.cloudfront.net/assets/gallery-4d7f483fe837196c32d1d0408b3711db.js" type="text/javascript"></script>
<div class="page-header container-16 clearfix" id="subhead">
<div class="studio-width">
<div class="grid-12">
<form action="/search" id="search_form" method="get" name="search_form">
<input class="text-half-left form-text" id="q" name="q" type="text">
<span class="go">
<button class="form-button button-half-right" type="submit" value="Search">
<img alt="search" src="//d1099yxbcpf3k9.cloudfront.net/assets/search-e8b5079b63bf3e703dbd448a3fe4e050.png">
</button>
</span>
</form>
</div>
</div>
</div>

<script>
  var base_url = "https://susestudio.com/auth/open_id";
  var return_to = "https%3A%2F%2Fsusestudio.com%2Fa%2Fbc6CNt%2Fredflag-os-opensuse-13-2";
</script>

<div class="container-16 wide pad-top-6 clearfix studio-width" id="appliance-view">
<div class="grid-2">
<img alt="" class="appliance-logo" src="//d1099yxbcpf3k9.cloudfront.net/theme/logo/thumbnail/782a21cd04710c114576180a58c55522">
&nbsp;
</div>
<div class="grid-10" id="appliance-info">
<h1>
RedFlag OS OpenSUSE 13.2
</h1>
<div title="1 rating" class=""><form class="rating-container left"><div class="ui-stars-small ui-stars-star ui-stars-star-disabled  ui-stars-star-on"><a>1</a></div><div class="ui-stars-small ui-stars-star ui-stars-star-disabled  ui-stars-star-on"><a>2</a></div><div class="ui-stars-small ui-stars-star ui-stars-star-disabled  ui-stars-star-on"><a>3</a></div><div class="ui-stars-small ui-stars-star ui-stars-star-disabled  ui-stars-star-on"><a>4</a></div><div class="ui-stars-small ui-stars-star ui-stars-star-disabled "><a>5</a></div><input type="hidden" name="undefined" value="0" disabled="disabled"></form></div>
<header class="info group">
<div class="user">
Published
by <a href="https://susestudio.com/a/bc6CNt">CoryGreen</a>
</div>
<div class="basedon">
Based on
<a href="/search?b=13.2">openSUSE 13.2</a>
64-bit x86
</div>
<div class="homepage">
Homepage at
<a href="http://redflag.tk/OPenSUSE132" target="blank">http://redflag.tk/OPenSUSE132</a>
</div>
</header>

<div class="description">
<p><strong>RedFlag OS</strong> is a Distro of <em>Open SuSE 13.2</em> for a casual writer, critic, or anything along those means! Packed with Libre Office and much more! Browse the Web with Mozilla Firefox, and play some bad <span class="caps">GNOME</span> games!</p>
</div>
<div class="right pad-right-6">
<a href="#discussion" class="comments">0 comments</a>
</div>
<section id="appliance-downloads">
<h2>Download</h2>
<div id="sparkline">
<!-- /= download_graph(@appliance) -->
</div>
<div class="group ui-tabs ui-widget ui-widget-content ui-corner-all ui-tabs-collapsible" id="downloads"><ul class="dl_tabs ui-tabs-nav ui-helper-reset ui-helper-clearfix ui-widget-header ui-corner-all"><li class="ui-state-default ui-corner-top"><a href="#physical">
<img alt="Null" class="dl_icon dl_physical" src="//d1099yxbcpf3k9.cloudfront.net/assets/null-b3f96f160b75b1b49b426754ba188fe8.gif">
Physical
</a></li></ul>
<section class="group ui-tabs-panel ui-widget-content ui-corner-bottom ui-tabs-hide" id="physical">

<h4>Live CD / DVD (.iso)</h4>
<div class="notes">
<p>Use this format if you want to burn your appliance on CD or DVD. This is the easiest way to prepare bootable media. Simply download the .iso file and burn it to disk via any existing OS.</p>
</div>
<footer>
<a href="/help/use/live-image.html" target="_blank">View install instructions...</a>
<div class="float-right">
<a href="#" class="dl_button login_button" data-format="iso" title="Download Live CD / DVD (.iso)">Download</a>
<div class="block details dl_type icon image-type-iso">Live CD / DVD (.iso),&nbsp;
725 MB,&nbsp;
x86_64<div class="md5">
MD5:
dec3ef055727c31dcf321212d27976db</div></div>

</div>
</footer>
</section>
</div>
</section>
<section class="group release-notes">
<h2>Release notes</h2>
<section class="notes">
<p>
</p><p>Will be updated very soon. Not final version. Meant for writers. Not gamers. Nor people expecting a <span class="caps">SUPER</span> fast OS.</p>
<p><strong>(First boot takes 5 minutes, Sorry)</strong></p>
<p></p>
</section>
</section>

<div id="technical_details">
<h1>Technical Details</h1>
<section class="configuration">
<h2>Appliance configuration</h2>
<section class="group account-info">
<h3>Accounts</h3>
<table class="list info nohover">
  <thead>
    <tr>
      <th>User</th>
      <th>Password</th>
    </tr>
  </thead>
  <tbody>
      <tr>
        <td>root</td>
          <td>linux</td>
      </tr>
  </tbody>
</table>

</section>
<section class="group settings-info">
<h3>Basic settings</h3>
<table class="list nohover info">
<tbody>
<tr>
<th>Keyboard:</th>
<td>english-us</td>
</tr>
<tr>
<th>Time zone:</th>
<td>UTC</td>
</tr>
<tr>
<th>Language:</th>
<td>en_US.UTF-8</td>
</tr>
<tr>
<th>Network:</th>
<td>dhcp</td>
</tr>
<tr>
<th>Firewall:</th>
<td>enabled</td>
</tr>
</tbody>
</table>
</section>
<section class="group software-info">
<h3>Software</h3>
0 patterns, 743 packages
<br>
<a href="/a/bc6CNt/redflag-os-opensuse-13-2/packages?image_type=iso&amp;version=0.0.3" onmouseclick="popout" target="_blank">
View package list…
</a>
</section>
</section>

<section id="security-summary">
<h2>Security summary</h2>
<ul class="security-points">
<li class="repositories valid">
<img alt="Null" class="sp-icon" src="//d1099yxbcpf3k9.cloudfront.net/assets/null-b3f96f160b75b1b49b426754ba188fe8.gif">
<div class="content">
<h4 class="vertical-center">Only official software sources are included.</h4>
</div>
</li>
<li class="packages valid">
<img alt="Null" class="sp-icon" src="//d1099yxbcpf3k9.cloudfront.net/assets/null-b3f96f160b75b1b49b426754ba188fe8.gif">
<div class="content">
<h4 class="vertical-center">No custom software packages were uploaded.</h4>
</div>
</li>
<li class="overlay-files valid">
<img alt="Null" class="sp-icon" src="//d1099yxbcpf3k9.cloudfront.net/assets/null-b3f96f160b75b1b49b426754ba188fe8.gif">
<div class="content">
<h4 class="vertical-center">No files were uploaded.</h4>
</div>
</li>
<li class="scripts valid">
<img alt="Null" class="sp-icon" src="//d1099yxbcpf3k9.cloudfront.net/assets/null-b3f96f160b75b1b49b426754ba188fe8.gif">
<div class="content">
<h4 class="vertical-center">No custom scripts were enabled.</h4>
</div>
</li>
</ul>
</section>

</div>
</div>
<div class="grid-4" id="appliance-view-sidebar">
<div id="sidebar_right">
<h2 class="first">Version 0.0.3</h2>
<section class="group info">
Updated <time class="timeago" datetime="2016-01-25T03:06:53Z" title="Monday, 25 January 2016">4 days ago</time>
</section>
<section class="group actions">
<nav>
</nav>
</section>
<section class="group testdrive">
<h3>Testdrive</h3>
<a href="#" class="login_button testdrive tipdir-lm" title="Run in Testdrive"><div class="testdrive-preview" style="background-image: url(&quot;//d1099yxbcpf3k9.cloudfront.net/theme/background/preview/f7b5b907a57730f408fe4f2603632a9c&quot;);">
<div class="play"></div>
<div class="logo" style="background-image: url(&quot;//d1099yxbcpf3k9.cloudfront.net/theme/logo/preview/782a21cd04710c114576180a58c55522&quot;);"></div>
</div>
</a><div class="note">
<!-- /= _("Test this appliance live through your web browser") -->
</div>
</section>
<section class="group tags">
<h3>Tags</h3>
<a href="/search?q=tag%3Awritter" title="Show 1 appliance tagged with 'writter'">writter</a>, <a href="/search?q=tag%3Acritic" title="Show 1 appliance tagged with 'critic'">critic</a>, <a href="/search?q=tag%3Alinux" title="Show 138 appliances tagged with 'linux'">linux</a>, <a href="/search?q=tag%3Afree" title="Show 28 appliances tagged with 'free'">free</a>
</section>
<section class="group user gravatar">
<a href="https://susestudio.com/a/bc6CNt"><img alt="CoryGreen" height="32" src="//d1099yxbcpf3k9.cloudfront.net/assets/avatar-7b6d3b5f02c21999b212ccbbd11a6840.png" width="32">View all appliances published by <strong>CoryGreen</strong></a>
</section>
<section>
<div class="message notice advert-signup">
Once you <a href="#login" id="sidebar-signin">sign in</a> with an account, you can:
<ul>
<li>Download</li>
<li>Clone</li>
<li>Testdrive from your browser</li>
<li>Comment</li>
<li>Submit Ratings</li>
<li>Create with SUSE Studio</li>
<li>Publish to Gallery</li>
</ul>
</div>
</section>
</div>

</div>
<div class="container-16 wide clearfix">
<div class="prefix-2 grid-10 suffix-4">
<h2 id="discussion">Comments</h2>
<div class="group">
<div id="comments" class="hoverable">
<p>
You need to 
<a href="#login">sign in</a>
to comment
</p>
<h3>Everyone's comments</h3>
<section class="comments">
<p id="no_comments_yet">
No comments yet
</p>
</section>
</div>

</div>
</div>
</div>
<script>
  $('.testdrive-preview').css('background-image','url(//d1099yxbcpf3k9.cloudfront.net/theme/background/preview/f7b5b907a57730f408fe4f2603632a9c)');
  $('.logo').css('background-image','url(//d1099yxbcpf3k9.cloudfront.net/theme/logo/preview/782a21cd04710c114576180a58c55522)');
  $('form.rating-container').stars({
    inputType: "select",
    disabled: false,
    cancelShow: false,
    callback: function(ui, type, val) {
      Q.add(
        {
        dataType: "json",
        type: "POST",
        url: "/rating/create",
        data:  {
          authenticity_token:_token,
          appliance_id:1526703,
          value: val
          },
        complete: function(xhr) {
            if (xhr.status === 200) {
              var json = $.parseJSON(xhr.responseText);
              $('form.rating-container').parent().attr("title", json.count).tipify();
            }
          }
        }
      );
    }
  });
  APPLIANCEID = '1526703';
  VERSION = '0.0.3';
</script>
</div>

</div>
<div id="popup-software" class="popup-wrap popup-shadow" style="display: none;"><div class="popup "></div></div></div>
<div id="page-loading">Loading, please wait...</div>
<div id="new_footer">
<div id="content_footer">
<div id="links_footer">
<ul class="links">
<li class="first">
<a href="/help" target="_blank">Help</a>
|
</li>
<li>
<a href="//susestudio.com/forum" target="_blank">Forum</a>
|
</li>
<li>
<a href="/artwork/" target="_blank">Logos &amp; badges</a>
|
</li>
<li>
<a href="/jobs/" target="_blank">Jobs</a>
</li>
</ul>
<div class="copy">
©
2016
Novell, Inc.
<a href="http://novell.com/company/legal/" target="_blank">Legal</a>
<a href="http://novell.com/company/policies/privacy/" target="_blank">Privacy</a>
</div>
</div>
<div class="social-footer">
<li class="tipdir-tc" style="border-right: none; padding-right: 0px;" title="Blog">
<a href="http://blog.susestudio.com" target="_blank">
<i class="icon-blogger-sign icon-2x"></i>
</a>
</li>
<li class="tipdir-tc" title="Facebook">
<a href="http://facebook.com/susestudio" target="_blank">
<i class="icon-facebook-sign icon-2x"></i>
</a>
</li>
<li class="tipdir-tc" title="Google+">
<a href="https://google.com/+susestudio" target="_blank">
<i class="icon-google-plus-sign icon-2x"></i>
</a>
</li>
<li class="tipdir-tc" title="Twitter">
<a href="http://twitter.com/susestudio" target="_blank">
<i class="icon-twitter-sign icon-2x"></i>
</a>
</li>
</div>
</div>
</div>

<script type="text/javascript">

</script>

<script src="https://beans.opensuse.org/piwik/piwik.js" type="text/javascript"></script>
<script>
  var pkBaseURL = "https://beans.opensuse.org/piwik/";
  try {
    var piwikTracker = Piwik.getTracker(pkBaseURL + "piwik.php", 3);
    piwikTracker.trackPageView();
    piwikTracker.enableLinkTracking();
  } catch( err ) {}
</script>
<noscript>&lt;p&gt;&lt;img alt='' src='https://beans.opensuse.org/piwik/piwik.php?idsite=3' style='border:0'&gt;&lt;/p&gt;</noscript>




</body></html>`