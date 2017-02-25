<h2>Windows 7 64 位元環境專用的可攜 Python3.4 解譯環境與 Leo Editor 5.4 版編輯器下載: <a href="https://drive.google.com/file/d/0B4Mag7sUlF3kN0NpRVc1U01VSWM/view?usp=sharing">Ana3__win7_64_201612.7z</a></h2>
<h2>子模組</h2>
<p>用Bg1的名稱把https://github.com/40423226/2017springcd_bg1的倉儲加入為子模組</p>
<pre>git submodule add -b gh-pages <u>子模組網址</u> <u>子模組名稱</u>
(例如:git submodule add -b gh-pages https://github.com/40423226/2017springcd_bg1 Bg1)</pre>
<p>抓對應子模組的版本</p>
<pre>git submodule update --init --recursive</pre>
<p>更新子模組的資料,甚至更新子模組裡子模組的資料</p>
<pre>git submodule foreach "(git checkout gh-pages; git pull)&"</pre>