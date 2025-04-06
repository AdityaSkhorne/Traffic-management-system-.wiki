Welcome to the Traffic-management-system- wiki!
<html>
<body>
<!--StartFragment--><h2 data-start="118" data-end="149" class="">🚦 Traffic Management System</h2>
<p data-start="151" data-end="399" class="">Welcome to the <strong data-start="166" data-end="195">Traffic Management System</strong> Wiki. This project is a vehicle rental system developed in <strong data-start="255" data-end="262">C++</strong>. It is designed to help manage <strong data-start="294" data-end="303">users</strong>, <strong data-start="305" data-end="317">vehicles</strong>, and <strong data-start="323" data-end="332">trips</strong> efficiently through file-based storage and object-oriented design.</p>
<hr data-start="401" data-end="404" class="">
<h3 data-start="406" data-end="430" class="">📁 Project Structure</h3>
<div class="overflow-x-auto contain-inline-size">
File / Folder | Description
-- | --
Application.cpp/.h | Entry point and UI logic for managing the system
Database.cpp/.h | Handles input/output operations with files
Trip.cpp/.h | Manages trip-related information
User.cpp/.h | Stores and manages user details
Vehicle.cpp/.H | Manages vehicle information
Table.cpp/.h | A generic table structure to store various entities
Date.cpp/.h | Date class used for trip and rental data
String_Helper.cpp/.H | Utility functions for string manipulation
Database_Templates.cpp | Generic template-based DB handling logic

</div>
<hr data-start="1576" data-end="1579" class="">
<h3 data-start="1581" data-end="1605" class="">🧠 Key Concepts Used</h3>
<ul data-start="1607" data-end="1895">
<li data-start="1607" data-end="1718" class="">
<p data-start="1609" data-end="1642" class=""><strong data-start="1609" data-end="1640">Object-Oriented Programming</strong></p>
<ul data-start="1645" data-end="1718">
<li data-start="1645" data-end="1660" class="">
<p data-start="1647" data-end="1660" class="">Inheritance</p>
</li>
<li data-start="1663" data-end="1678" class="">
<p data-start="1665" data-end="1678" class="">Abstraction</p>
</li>
<li data-start="1681" data-end="1699" class="">
<p data-start="1683" data-end="1699" class="">Virtualization</p>
</li>
<li data-start="1702" data-end="1718" class="">
<p data-start="1704" data-end="1718" class="">Polymorphism</p>
</li>
</ul>
</li>
<li data-start="1720" data-end="1745" class="">
<p data-start="1722" data-end="1745" class=""><strong data-start="1722" data-end="1743">Templates and STL</strong></p>
</li>
<li data-start="1746" data-end="1773" class="">
<p data-start="1748" data-end="1773" class=""><strong data-start="1748" data-end="1771">File I/O Operations</strong></p>
</li>
<li data-start="1774" data-end="1800" class="">
<p data-start="1776" data-end="1800" class=""><strong data-start="1776" data-end="1798">Exception Handling</strong></p>
</li>
<li data-start="1801" data-end="1895" class="">
<p data-start="1803" data-end="1835" class=""><strong data-start="1803" data-end="1833">Smart Reference Management</strong></p>
<ul data-start="1838" data-end="1895">
<li data-start="1838" data-end="1895" class="">
<p data-start="1840" data-end="1895" class="">Constant references to avoid accidental data corruption</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1897" data-end="1900" class="">
<h3 data-start="1902" data-end="1929" class="">🔧 Core Functionalities</h3>
<ul data-start="1931" data-end="2177">
<li data-start="1931" data-end="1982" class="">
<p data-start="1933" data-end="1982" class="">🚗 Add new <strong data-start="1944" data-end="1956">vehicles</strong>, <strong data-start="1958" data-end="1967">users</strong>, and <strong data-start="1973" data-end="1982">trips</strong></p>
</li>
<li data-start="1983" data-end="2030" class="">
<p data-start="1985" data-end="2030" class="">📝 Edit existing vehicle and trip information</p>
</li>
<li data-start="2031" data-end="2092" class="">
<p data-start="2033" data-end="2092" class="">🔍 View <strong data-start="2041" data-end="2052">history</strong> of past trips or <strong data-start="2070" data-end="2092">upcoming schedules</strong></p>
</li>
<li data-start="2093" data-end="2177" class="">
<p data-start="2095" data-end="2177" class="">🗃️ Data is read from files into memory for efficient access using a <code data-start="2164" data-end="2171">Table</code> class</p>
</li>
</ul>
<hr data-start="2179" data-end="2182" class="">
<h3 data-start="2184" data-end="2208" class="">💡 Design Highlights</h3>
<ul data-start="2210" data-end="2427">
<li data-start="2210" data-end="2257" class="">
<p data-start="2212" data-end="2257" class="">Data abstraction through the <code data-start="2241" data-end="2251">Database</code> class</p>
</li>
<li data-start="2258" data-end="2314" class="">
<p data-start="2260" data-end="2314" class="">Indexed access via overloaded <code data-start="2290" data-end="2294">[]</code> operator in <code data-start="2307" data-end="2314">Table</code></p>
</li>
<li data-start="2315" data-end="2372" class="">
<p data-start="2317" data-end="2372" class="">Separation of logic via header and implementation files</p>
</li>
<li data-start="2373" data-end="2427" class="">
<p data-start="2375" data-end="2427" class="">Constant references used to enforce safe data access</p>
</li>
</ul>
<hr data-start="2429" data-end="2432" class="">
<h3 data-start="2434" data-end="2459" class="">🏗️ How to Contribute</h3>
<ol data-start="2461" data-end="2707">
<li data-start="2461" data-end="2483" class="">
<p data-start="2464" data-end="2483" class="">Fork the repository</p>
</li>
<li data-start="2484" data-end="2546" class="">
<p data-start="2487" data-end="2546" class="">Create a feature branch<br data-start="2510" data-end="2513">
<code data-start="2516" data-end="2546">git checkout -b feature-name</code></p>
</li>
<li data-start="2547" data-end="2623" class="">
<p data-start="2550" data-end="2623" class="">Make your changes and commit<br data-start="2578" data-end="2581">
<code data-start="2584" data-end="2623">git commit -m "Describe your feature"</code></p>
</li>
<li data-start="2624" data-end="2680" class="">
<p data-start="2627" data-end="2680" class="">Push to your fork<br data-start="2644" data-end="2647">
<code data-start="2650" data-end="2680">git push origin feature-name</code></p>
</li>
<li data-start="2681" data-end="2707" class="">
<p data-start="2684" data-end="2707" class="">Open a <strong data-start="2691" data-end="2707">Pull Request</strong></p>
</li>
</ol>
<hr data-start="2709" data-end="2712" class="">
<h3 data-start="2714" data-end="2745" class="">🏅 Contribution Recognition</h3>
<p data-start="2747" data-end="2801" class="">To show daily contributions (green squares on GitHub):</p>
<ul data-start="2803" data-end="3015">
<li data-start="2803" data-end="2856" class="">
<p data-start="2805" data-end="2856" class="">Make <strong data-start="2810" data-end="2832">individual commits</strong> for each file or change</p>
</li>
<li data-start="2857" data-end="2893" class="">
<p data-start="2859" data-end="2893" class="">Commit using the current date/time</p>
</li>
<li data-start="2894" data-end="2957" class="">
<p data-start="2896" data-end="2957" class="">Use branches and <strong data-start="2913" data-end="2930">pull requests</strong> often for tracked activity</p>
</li>
<li data-start="2958" data-end="3015" class="">
<p data-start="2960" data-end="3015" class="">Enable GitHub profile <strong data-start="2982" data-end="3015">contribution graph visibility</strong></p></li></ul><!--EndFragment-->
</body>
</html>