const RUNPROTOCOL = "https";
const VIDEO_PLAYER = 'jsmpeg'; //'h264';
const LAUNCH_STREAMPUMP_SERVICE = true;

const CONTINUOUS_RECORDING = true;
const RECORDING_RETENTION_DAYS = 5;
const FOOTAGE_RETENTION_DAYS = 30;

const SENDING_ALERT_EMAIL = false;

const RABBITMQ_USER = 'guest';
const RABBITMQ_PASSWORD = 'guest';

const SSL_KEY_FILE = './sslcert/192.168.1.167-key.pem';
const SSL_CERT_FILE = './sslcert/192.168.1.167.pem';

const DEFAULT_TOKEN_EXPIRY_SECONDS = 30000;
const DEFAULT_LOGIN_EXPIRY_SECONDS = 60 * 60 * 24;

const DEFAULT_AUDIENCE = 'stream-server';


//-------------------------------------------------------------------------------------------------
const CLIENTSECRETS = {
    app1: 'app1-secret',
    app2: 'app2-secret',
    liveviewapp: 'liveviewapp-secret',
    streampump: 'streampump-secret',
    ffmpegservice: 'ffmpeg-service-secret'
};

//-------------------------------------------------------------------------------------------------
const USERACCOUNTS = {
    admin: {
        password: 'admin!23',
        roles: ['administrators'],
    },
    viewer: {
        password: 'Viewer_Password!23',
        roles: ['viewers'],
    },
    streampump_user: {
        password: 'StreamPump_Password!23',
        roles:['']
    }
};

//-------------------------------------------------------------------------------------------------
const CV_OPTIONS = {
    width:640,
    height:480,
    fps:15, 
    mincontourarea:500,
    motionframesrequired:5, 
    preseconds:2,
    postseconds:8,
    executionprovider:'cpu', //'dml',
    targetclasses: {
        0: "person",
        2: "car",
        15: "cat",
        16: "dog"
    },
    object_confidence_threshold:0.45,
}

//-------------------------------------------------------------------------------------------------
const SITE_CAMERAS = [  
    {  
        "siteid":"my_home", 
        "cameraid": "my_web_camera_15", 
        "label":"My Web Camera 15", 
        "videodevice":"Logi C270 HD WebCam", 
        "audiodevice":"",
        "streamsource":"video", 
        "cameraip":"", 
        "rtsp":"", 
        "rtspport":"", 
        "rtspuser":"", 
        "rtsppwd":"", 
		"fps":25,
		"width":1280,
		"height":720,
        //"c_v":"mpeg1video",   //"libx264", "h264_nvenc", "h264_qsv", "mpeg1video"
		"b_v": "2M",
		"audio": false,
		"audioformat":"mp2",
        "nostats":"-nostats",
		"player":`${VIDEO_PLAYER}`,      //target player: jsmpeg or jsmpeg-h264
        "runs_on":"cpu",                 //source is video, player is jsmpeg, runs_on can only be 'cpu'. ffmpeg can't use gpu to grab source stream and transcode it to mpeg1video.                       
        "enabled":false,
    },

    {  
        "siteid":"my_home", 
        "cameraid": "my_web_camera 10", 
        "label":"My Web Camera 10", 
        "videodevice":"Integrated Webcam", 
        "audiodevice":"",
        "streamsource":"video", 
        "cameraip":"", 
        "rtsp":"", 
        "rtspport":"", 
        "rtspuser":"", 
        "rtsppwd":"", 
		"fps":25,
		"width":1280,
		"height":720,
        //"c_v":"mpeg1video",   //"libx264", "h264_nvenc", "h264_qsv", "mpeg1video"        
		"b_v": "4M",
		"audio": false,
		"audioformat":"mp2",
        "nostats":"-nostats",
		"player":`${VIDEO_PLAYER}`,
        "runs_on":"cpu",        //ffmpeg will run on cpu, cuda, qvs         
        "enabled":false,        
    }, 
    
    {
        "siteid":"my_home",
        "cameraid":"front_door_cam", 
        "label":"Front Door Camera", 
        "videodevice":"",
        "audiodevice":"",      
        "streamsource":"rtsp", 
        "cameraip":"192.168.1.168", 
        "rtsp":"rtsp://[user]:[pwd]@192.168.1.168:554/stream0", 
        "rtspport":"554", 
        "rtspuser":"", 
        "rtsppwd":"", 
		"fps":25,
		"width":1920,
		"height":1080,       
		"b_v": "4M",
		"audio": false,
		"audioformat":"mp2",
        "nostats":"-nostats",        
		"player":`${VIDEO_PLAYER}`,
        "runs_on":"cpu",       //rtsp cam can run on cpu or gpu if you have one         
        "enabled":false,
    },  

    {  
        "siteid": "my_home", 
        "cameraid" :"my_desktop_cam", 
        "label":"My Desktop Cam", 
        "videodevice":"Brio 100",
        "audiodevice":"",
        "streamsource":"video", 
        "cameraip":"", 
        "rtsp":"", 
        "rtspport":"", 
        "rtspuser":"", 
        "rtsppwd":"",
		"fps":25,
		"width":1280,
		"height":720,
		"b_v": "2M",
		"audio": false,
		"audioformat":"mp2",
        "nostats":"-nostats",        
		"player":`${VIDEO_PLAYER}`,
        "runs_on":"cpu",        //source is video, player is jsmpeg, runs_on can only be 'cpu'. ffmpeg can't use gpu to grab source stream and transcode it to mpeg1video.       
        "enabled":false,                         
    },

    {
        "siteid":"my_home",
        "cameraid":"back_yard_cam", 
        "label":"Back Yard Camera", 
        "videodevice":"",
        "audiodevice":"",
        "streamsource":"rtsp", 
        "cameraip":"", 
        "rtsp": "", 
        "rtspport":"554", 
        "rtspuser":"", 
        "rtsppwd":"",
		"fps":25,
		"width":1280,
		"height":720,
		"b_v": "2M",
		"audio": false,
		"audioformat":"mp2",
        "nostats":"",   
		"player":`${VIDEO_PLAYER}`,      //will use jsmpeg player
        "runs_on":"cpu",        //ffmpeg will run on cpu, cuda, qvs        
        "enabled":false,                               
    },  
    
    {
        "siteid":"my_home",
        "cameraid":"drive_way_cam", 
        "label":"Drive Way Camera", 
        "videodevice":"",
        "audiodevice":"",
        "streamsource":"rtsp", 
        "cameraip":"", 
        "rtsp":"", 
        "rtspport":"554", 
        "rtspuser":"", 
        "rtsppwd":"", 
		"fps":25,
		"width":1280,
		"height":720,
        //"c_v":"mpeg1video",   //"libx264", "h264_nvenc", "h264_qsv", "mpeg1video"        
		"b_v": "2M",
		"audio": false,
		"audioformat":"mp2",
        "nostats":"",
		"player":`${VIDEO_PLAYER}`,
        "runs_on":"cpu",        //ffmpeg will run on cpu, cuda, qvs 
        "enabled":false,                              
    }, 
    
    {
        "siteid":"my_home",
        "cameraid":"baby_room_camera", 
        "label":"Baby Room Camera", 
        "videodevice":"",
        "audiodevice":"",
        "streamsource":"rtsp", 
        "cameraip":"", 
        "rtsp":"", 
        "rtspport":"", 
        "rtspuser":"", 
        "rtsppwd":"", 
		"fps":25,
		"width":1280,
		"height":720,
		"b_v": "2M",
		"audio": false,
		"audioformat":"mp2",
        "nostats":"",
		"player":`${VIDEO_PLAYER}`,
        "runs_on":"cpu",        //ffmpeg will run on cpu, cuda, qvs         
        "enabled":false,                             
    },     
     
]

const DRAWTEXT = `-vf "drawtext=fontfile='./DejaVuSans.ttf':text='%{localtime}':fontcolor=white:fontsize=24:x=10:y=10"`;

//-------------------------------------------------------------------------------------------------
const FFMPEGCMD_TEMPLATE_VS_PLAYER = [
    {   
        // No. 1
        // use CPU
        // 1. device: CPU
        // 2. source: VIDEO (built-in/USB cam)
        // 3. target: mpeg1video
        // for built-in/USB cams as video source and target video format mpeg1video, it has to run on cpu. it cannot run on gpu (cuda)  
        "playerid":"jsmpeg","streamsource":"video","runs_on":"cpu","ffmpegcmd":
        "ffmpeg -rtbufsize 1024M -thread_queue_size 1024 -f dshow -i video=\"${VIDEODEVICE}\"${AUDIODEVICE} -vf \"drawtext=fontfile='./DejaVuSans.ttf':text='%{localtime}':fontcolor=white:fontsize=12:x=10:y=10\" -r ${FPS} -s ${WIDTH}x${HEIGHT} -pix_fmt yuv420p -c:v mpeg1video -b:v ${B_V} ${AUDIOOPTIONS} ${NOSTATS} -tune zerolatency -f mpegts ${HTTP_PROTOCOL}://${STREAM_SERVICE_IP_PORT}/${TOKEN}/streaming/${CAMERA_ID}",
    },

    {
        // No. 2
        // use CPU
        // 1. device: CPU
        // 2. source: RTSP
        // 3. target: mpeg1video
        // for rtsp cameras and when target video format is mpeg1video, use this template. It runs on cpu
        "playerid":"jsmpeg","streamsource":"rtsp","runs_on":"cpu","ffmpegcmd":
        "ffmpeg -i ${RTSP} -vf \"drawtext=fontfile='./DejaVuSans.ttf':text='%{localtime}':fontcolor=white:fontsize=24:x=10:y=10\" -r ${FPS} -s ${WIDTH}x${HEIGHT} -pix_fmt yuv420p -c:v mpeg1video -b:v ${B_V} ${AUDIOOPTIONS} ${NOSTATS} -f mpegts ${HTTP_PROTOCOL}://${STREAM_SERVICE_IP_PORT}/${TOKEN}/streaming/${CAMERA_ID}",
    },

    {
        // No. 3
        // use CPU
        // 1. device: CPU
        // 2. source: VIDEO (built-in/USB cam)
        // 3. target: H264
        // for built-in/USB cameras and targeting video format H264 and there is no gpu available to use.
        "playerid":"h264", "streamsource":"video","runs_on":"cpu","ffmpegcmd":
        "ffmpeg -rtbufsize 100M -f dshow -i video=\"${VIDEODEVICE}\"${AUDIODEVICE} -vf \"drawtext=fontfile='./DejaVuSans.ttf':text='%{localtime}':fontcolor=white:fontsize=12:x=10:y=10\" -r ${FPS} -s ${WIDTH}x${HEIGHT} -pix_fmt yuv420p -c:v libx264 -b:v ${B_V} -bufsize 1500k -force_key_frames \"expr:gte(t,n_forced*1)\" -profile:v baseline ${AUDIOOPTIONS} -tune zerolatency ${NOSTATS} -f mpegts ${HTTP_PROTOCOL}://${STREAM_SERVICE_IP_PORT}/${TOKEN}/streaming/${CAMERA_ID}",
    },    

    {
        // No. 4
        // use CPU
        // 1. device: CPU
        // 2. source: RTSP
        // 3. target: H264
        // for rtsp cameras, targeting video format to be h264, and there is no gpu (cuda/qsv) available to use.
        "playerid":"h264", "streamsource":"rtsp","runs_on":"cpu","ffmpegcmd":
        "ffmpeg -i ${RTSP} -vf \"drawtext=fontfile='./DejaVuSans.ttf':text='%{localtime}':fontcolor=white:fontsize=24:x=10:y=10\" -r ${FPS} -s ${WIDTH}x${HEIGHT} -pix_fmt yuv420p -c:v libx264 -b:v ${B_V} -bufsize 1500k -force_key_frames \"expr:gte(t,n_forced*1)\" -profile:v baseline -tune zerolatency ${NOSTATS} -f mpegts ${HTTP_PROTOCOL}://${STREAM_SERVICE_IP_PORT}/${TOKEN}/streaming/${CAMERA_ID}",
    },

    {
        // No. 5
        // use GPU
        // 1. device: GPU/CUDA
        // 2. source: RTSP
        // 3. target: mpeg1video
        // If you have gpu, your video source is rtsp and you want your targeting video format to be mpeg1video, then use this one
        "playerid":"jsmpeg","streamsource":"rtsp","runs_on":"cuda","ffmpegcmd":       //
        "ffmpeg -hwaccel cuda -i ${RTSP} -vf \"drawtext=fontfile='./DejaVuSans.ttf':text='%{localtime}':fontcolor=white:fontsize=24:x=10:y=10\" -r ${FPS} -s ${WIDTH}x${HEIGHT} -pix_fmt yuv420p -c:v mpeg1video -b:v ${B_V} ${AUDIOOPTIONS} ${NOSTATS} -f mpegts ${HTTP_PROTOCOL}://${STREAM_SERVICE_IP_PORT}/${TOKEN}/streaming/${CAMERA_ID}",
        //For cameras supporting RTSP and targeting mpeg1video format, -hwaccel cuda can place rtsp stream load of H264/265 foramt into GPU's video decode and accelerate processing speed
    },

    {
        // No. 6
        // use GPU/CUDA
        // 1. device: GPU
        // 2. source: VIDEO (built-in/USB cam)
        // 3. target: H264
        // if you have gpu, your video source is video (built-in / USB cameras) , and you want your target video format to be H264, the use this one
        "playerid":"h264", "streamsource":"video","runs_on":"cuda","ffmpegcmd":
        //"ffmpeg -rtbufsize 1024M -f dshow -i video=\"${VIDEODEVICE}\"${AUDIODEVICE} -vf \"drawtext=fontfile='./DejaVuSans.ttf':text='%{localtime}':fontcolor=white:fontsize=12:x=10:y=10\" -r ${FPS} -s ${WIDTH}x${HEIGHT} -c:v h264_nvenc -pix_fmt yuv420p -b:v ${B_V} -bufsize 1500k -force_key_frames \"expr:gte(t,n_forced*1)\" -profile:v baseline ${AUDIOOPTIONS} ${NOSTATS} -f mpegts ${HTTP_PROTOCOL}://${STREAM_SERVICE_IP_PORT}/${TOKEN}/streaming/${CAMERA_ID}",
        "ffmpeg -hwaccel cuda -hwaccel_output_format cuda -rtbufsize 1024M -f dshow -i video=\"${VIDEODEVICE}\"${AUDIODEVICE} -vf \"drawtext=fontfile='./DejaVuSans.ttf':text='%{localtime}':fontcolor=white:fontsize=12:x=10:y=10\" -r ${FPS} -s ${WIDTH}x${HEIGHT} -c:v h264_nvenc -pix_fmt yuv420p -b:v ${B_V} -bufsize 1500k -force_key_frames \"expr:gte(t,n_forced*1)\" -profile:v baseline ${AUDIOOPTIONS} ${NOSTATS} -f mpegts ${HTTP_PROTOCOL}://${STREAM_SERVICE_IP_PORT}/${TOKEN}/streaming/${CAMERA_ID}",
        //it seems to work the same w/o -hwaccel cuda -hwaccel_output_format cuda 
    },    

    {
        // No. 7
        // Use GPU/CUDA
        // 1. device: GPU
        // 2. source: RTSP
        // 3. target: H264
        // if you have gpu, your video source is RTSP, and you want your target video format to be H264, then use this one        
        "playerid":"h264", "streamsource":"rtsp","runs_on":"cuda","ffmpegcmd":
        "ffmpeg -hwaccel cuda -i ${RTSP} -vf \"drawtext=fontfile='./DejaVuSans.ttf':text='%{localtime}':fontcolor=white:fontsize=24:x=10:y=10\" -r ${FPS} -s ${WIDTH}x${HEIGHT} -pix_fmt yuv420p -c:v h264_nvenc -profile:v baseline -force_key_frames \"expr:gte(t,n_forced*1)\" ${NOSTATS} -f mpegts ${HTTP_PROTOCOL}://${STREAM_SERVICE_IP_PORT}/${TOKEN}/streaming/${CAMERA_ID}",
    }, 
            
]

//-------------------------------------------------------------------------------------------------
const EMAILINFO = {
    service:'gmail',
    user:'[yourgmailname]@gmail.com',
    pass:'your gmail pass key',
    sender: 'yourgmailname]@gmail.com',
    recipient: '[yourgmail_or_other_email_address, e,g., abcdc@hotmail.com]'
}

//-------------------------------------------------------------------------------------------------
module.exports = {
    RUNPROTOCOL:RUNPROTOCOL,
    LAUNCH_STREAMPUMP_SERVICE:LAUNCH_STREAMPUMP_SERVICE,
    RABBITMQ_USER:RABBITMQ_USER,
    RABBITMQ_PASSWORD:RABBITMQ_PASSWORD,
    DEFAULT_LOGIN_EXPIRY_SECONDS:DEFAULT_LOGIN_EXPIRY_SECONDS,
    DEFAULT_TOKEN_EXPIRY_SECONDS:DEFAULT_TOKEN_EXPIRY_SECONDS,
    DEFAULT_AUDIENCE:DEFAULT_AUDIENCE,
    CLIENTSECRETS:CLIENTSECRETS,
    USERACCOUNTS:USERACCOUNTS,
    SITE_CAMERAS:SITE_CAMERAS,
    FFMPEGCMD_TEMPLATE_VS_PLAYER:FFMPEGCMD_TEMPLATE_VS_PLAYER,
    SSL_KEY_FILE:SSL_KEY_FILE,
    SSL_CERT_FILE:SSL_CERT_FILE,
    SENDING_ALERT_EMAIL:SENDING_ALERT_EMAIL,
    EMAILINFO:EMAILINFO,
    CV_OPTIONS:CV_OPTIONS,
    CONTINUOUS_RECORDING:CONTINUOUS_RECORDING,
    RECORDING_RETENTION_DAYS:RECORDING_RETENTION_DAYS,
    FOOTAGE_RETENTION_DAYS:FOOTAGE_RETENTION_DAYS,
}
