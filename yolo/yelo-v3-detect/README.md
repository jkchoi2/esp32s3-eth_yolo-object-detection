# esp32s3-eth-webcam
Test WaveShare esp32s3-eth WebCam

## sdkconfig
esp32s3 psram을 설정을 위해, psram example을 만들고, sdkconfig, sdkconfig.ci.esp32s3_f4r8,sdkconfig.defaults
파일들을 복사해서 사용함.

Camera Configuration
 - Enable PSRAM DMA mode by default --> 이걸 체크하면 다음과 같은 오류가 나오고, 영상이 안나옴
	I (3359) ov5640: Calculated XVCLK: 20000000 Hz, REFIN: 10000000 Hz, VCO: 1800000000 Hz, PLL_CLK: 180000000 Hz, SYSCLK: 45000000 Hz, PCLK: 11250000 Hz    
	I (24909) SERVER: Set LED intensity to 0
	cam_hal: NO-EOI - JPEG end marker missing
	W (28909) cam_hal: Failed to get frame: timeout
	E (28909) SERVER: Camera capture failed
	E (28909) SERVER: Send frame failed
	I (28909) SERVER: Set LED intensity to 0
	W (28909) httpd_uri: httpd_uri: uri handler execution failed
	I (29939) SERVER: Set LED intensity to 0
	W (33939) cam_hal: Failed to get frame: timeout
	E (33939) SERVER: Camera capture failed
	E (33939) SERVER: Send frame failed


## Test
mDNS 드라이버 올라가있어, ip나, mDNS이름으로 esp32에 접근할수 있다.
ping esp32-camera
ping 192.168.0.2

- setup + mjpeg
	http://esp32-camera
	http://192.168.0.2

- video only
	http://192.168.0.2:81/stream
	http://esp32-camera:81/stream



## YOLO object detection
md yolo  <-- 폴더생성

- 가중치파일을 yolo폴더에 다운로드 
wget https://data.pjreddie.com/files/yolov3.weights	
wget https://pjreddie.com/media/files/yolov2-tiny.weights

- darknet cfg 파일 복사
https://github.com/pjreddie/darknet 에서 darknet-master.zip파일을 다운로드 후 cfg 폴더 안의 "yolov3.cfg" , "yolov2-tiny.cfg" 2개 파일을 
yolo폴더에 복사한다.

- opencv-python 설치
pip install opencv-python 


