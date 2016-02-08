document.addEventListener("deviceready", non, false);

localStorage.username="veera";
localStorage.password="1234";

function start_here(){
	if($("#VerificationCode").val()!="" && $("#VerificationCode2").val()!="")
		
	{
		var input=$("#VerificationCode").val();
		var input2=$("#VerificationCode2").val();
		alert(input+input2)
		if(localStorage.username==input &&  localStorage.password==input2)
		{
	captureVideo();
		}
		else{
		navigator.notification.alert("username and password mismATCHED","validation",null);
		
	}
	}
	else{
		navigator.notification.alert("please enter username and password","validation",null);
		
	}
	
	} 
function init() {
	
	
	document.querySelector("#takeVideo").addEventListener("touchend", function() {
		console.log("Take video");
		navigator.device.capture.captureVideo(captureSuccess, captureError, {limit: 1});
	}, false);
	
}

function captureError(e) {
	console.log("capture error: "+JSON.stringify(e));
}

function captureSuccess(s) {
	console.log("Success");
	console.dir(s[0]);
	var v = "<video controls='controls'>";
	v += "<source src='" + s[0].fullPath + "' type='video/mp4'>";
	v += "</video>";
	document.querySelector("#videoArea").innerHTML = v;
}



 function captureVideo() {
        // Launch device video recording application, 
        // allowing user to capture up to 3 video clips
        alert("captureVideo");
        var options = {
            limit : 3,
            duration : 10
        };
        navigator.device.capture.captureVideo(captureSuccess, captureError,
                options);
    }
    // Called when capture operation is finished
    function captureSuccess(
    mediaFiles) {
        alert("captureSuccess   ");
        var i, len;
        alert(mediaFiles.length);
        for (i = 0, len = mediaFiles.length; i < len; i += 1) {
			
			var v = "<video controls='controls'>";
	v += "<source src='" + s[i].fullPath + "' type='video/mp4'>";
	v += "</video>";
	document.querySelector("#videoArea").innerHTML = v;
			
            uploadFile(mediaFiles[i]);
        }
    }
    // Called if something bad happens.
    function captureError(error) {
        var msg = 'An error occurred during capture: ' + error.code;
        navigator.notification.alert(msg, null, 'Uh oh!');

    }
    // Upload files to server
    function uploadFile(mediaFile) {
        alert("uploadFile");
        var ft = new FileTransfer(), path = mediaFile.fullPath, name = mediaFile.name;
        alert("path:" + path);
        alert("name:" + name);
        ft.upload(path, "http://my.domain.com/upload.php", function(result) {
            navigator.notification.alert('Upload success: ' + result.responseCode);
           navigator.notification.alert(result.bytesSent + ' bytes sent');
        }, function(error) {
            navigator.notification.alert('Error uploading file ' + path + ': ' + error.code);
        }, {
            fileName : name
        });
		
		start_here();
    }