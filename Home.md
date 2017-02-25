<h2>Tiny2017_1GB.7z: <a href="https://drive.google.com/file/d/0B4Mag7sUlF3kb1BNOGpGaEN1c28/view?usp=sharing">下載</a></h2>
<h2>Tiny2017_50MB.7z: <a href="https://drive.google.com/file/d/0B4Mag7sUlF3kX1oxYzVPVlhIM3c/view?usp=sharing">下載</a></h2>
<h2>子模組</h2>
<p>用Bg1的名稱把https://github.com/40423226/2017springcd_bg1的倉儲加入為子模組</p>
<pre>git submodule add -b gh-pages <u>子模組網址</u> <u>子模組名稱</u>
(例如:git submodule add -b gh-pages https://github.com/40423226/2017springcd_bg1 Bg1)</pre>
<p>抓對應子模組的版本</p>
<pre>git submodule update --init --recursive</pre>
<p>更新子模組的資料,甚至更新子模組裡子模組的資料</p>
<pre>git submodule foreach "(git checkout gh-pages; git pull)&"</pre>