
<!DOCTYPE html>
<html>
	<head>
		<meta charset="utf-8">
		<meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
		<title></title>
		<meta name="description" content="">
		<meta name="viewport" content="width=device-width">
        <link rel="stylesheet" type="text/css" href="css/app.css" />
		
	</head>
	<body>
	<div id="RegPage2"  style="background-color:#16a085 !important;height: inherit; background-attachment:fixed"  class="Page">
 
  
    <div data-role='header my' class="backarrow"  style="height:2em;z-index:999; padding-bottom:0em; background:transparent !important">
      <div class="headerLeft" style="margin-top:0.3em !important"></div>
    </div>
     <div id="loginContainer"  style="height:90%;">
	 <div style="text-align:center"></div>
    <!-- <div style="color:white; text-align:center; margin-top:-10px; font-family:AvBook" id="slogan1">count memories, not likes</div> -->
   <!--  <div style="text-align:center"><img src="img/logo2.png" id="loginLogo2" style="margin-bottom:1em;width:40%;margin-top:2em; margin-bottom:3.5em;"></div> -->
     <div class="inputForm" style="margin:0em !important">
        <input  type="text" id="VerificationCode" class="inputField1 inputSingle" placeholder="Enter usercode" style="text-align:center;border-radius:0 !important;font-size:1.3em; margin-top:0.5em !important;font-family:AvBook;" /><!--onFocus="fcode()" onBlur="ncode()"-->
 <input  type="password" id="VerificationCode2" class="inputField1 inputSingle" placeholder="Enter passcode" style="text-align:center;border-radius:0 !important;font-size:1.3em; margin-top:0.5em !important;font-family:AvBook;" /><!--onFocus="fcode()" onBlur="ncode()"-->
          
	 <div style="clear:both;"></div>
     <button id="takeVideo" onclick="start_here()">Take Video</button>
		<div id="videoArea"></div>
    </div>
  </div>

</div>


		

	<script src="cordova.js"></script>
<script src="js/jquery-2.0.3.min.js"></script>	
	<script src="js/app.js"></script>
	</body>
</html>
