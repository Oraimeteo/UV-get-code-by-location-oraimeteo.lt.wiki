Welcome to the UV-get-code-by-location-oraimeteo.lt wiki!

Place file into FTP server example (yourdomain.com/uv)
Name it get-UV.php
Change in file this:
 $myLat = '54.687157';    // by your location
  $myLong = '25.279652';  //by your location
  $ourTZ = "Europe/Vilnius";  //NOTE: this *MUST* be set correctly by PHP time zones

Use this PHP code to display UV index: 
<?php 
    include("get-UV.php"); 
    print "$UVfcstUVI[0]"; 
 ?>

[OraiMeteo.LT demo page](https://oraimeteo.lt)