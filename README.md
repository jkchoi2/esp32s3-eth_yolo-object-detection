# esp32s3-eth-webcam + yolo
WaveShare esp32s3-eth 보드에 OV5640 카메라를 연결하여 ESP-IDF/VSCODE환경에서 WebCam을 구현함.
PC에 yolo-v3, yolo-v5를 설치하고 WebCam영상에서 object-detect를 테스트함.


## Screenshot
<p align="center">
<img src="screenshot/esp32s3-eth.png" width="45%" style="margin-right:10px"/>
<img src="screenshot/screenshot-yolo-v5.gif" width="45%"/>
</p>


## Hardware
- ESP32S3-ETH (waveshare)
- OV5640 5megpix camera


## sdkconfig
esp32s3 psram을 설정을 위해, psram example을 만들고, sdkconfig, sdkconfig.ci.esp32s3_f4r8,sdkconfig.defaults
파일들을 복사해서 사용함.

CONFIG_SPIRAM=y

sdkconfig일부
SPI RAM config
CONFIG_SPIRAM_MODE_OCT=y
CONFIG_SPIRAM_TYPE_AUTO=y
CONFIG_SPIRAM_CLK_IO=30
CONFIG_SPIRAM_CS_IO=26
CONFIG_SPIRAM_XIP_FROM_PSRAM=y
CONFIG_SPIRAM_FETCH_INSTRUCTIONS=y
CONFIG_SPIRAM_RODATA=y
CONFIG_SPIRAM_SPEED_80M=y
CONFIG_SPIRAM_SPEED=80
CONFIG_SPIRAM_BOOT_HW_INIT=y
CONFIG_SPIRAM_BOOT_INIT=y
CONFIG_SPIRAM_PRE_CONFIGURE_MEMORY_PROTECTION=y
CONFIG_SPIRAM_USE_MALLOC=y
CONFIG_SPIRAM_MEMTEST=y
CONFIG_SPIRAM_MALLOC_ALWAYSINTERNAL=16384
CONFIG_SPIRAM_MALLOC_RESERVE_INTERNAL=32768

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


## WebCam Test
mDNS 드라이버 올라가있어, ip나, mDNS이름으로 esp32에 접근할수 있다.
ping esp32-camera
ping 192.168.0.2

- setup + mjpeg
	http://esp32-camera
	http://192.168.0.2

- video only
	http://192.168.0.2:81/stream
	http://esp32-camera:81/stream


## YOLO-V3 object detection
- opencv-python 설치
pip install opencv-python 

- Test opencv
python	
import cv2
print(cv2.__version__)

- md yolo  <-- 폴더생성

- 가중치파일을 yolo폴더에 다운로드 
wget https://data.pjreddie.com/files/yolov3.weights	
wget https://pjreddie.com/media/files/yolov2-tiny.weights

- darknet cfg 파일 복사
https://github.com/pjreddie/darknet 에서 darknet-master.zip파일을 다운로드 후 cfg 폴더 안의 "yolov3.cfg" , "yolov2-tiny.cfg" 2개 파일을 
yolo폴더에 복사한다.

- yolo-v3 실행
python .\detect.py --weights yolov5m.pt --source http://esp32-camera:81/stream


## YOLO-V5 object detection

- ultralytics 설치
참조: https://github.com/ultralytics/yolov5/blob/master/README.md
pip install ultralytics

- Clone the YOLOv5 repository
git clone https://github.com/ultralytics/yolov5

- Navigate to the cloned directory
cd yolov5

- Install required packages
pip install -r requirements.txt

- mode파일은 소스내에서 PyTorch에서 자동다운로드 된다. 직접 download하여 복사해도된다.
yolov5s.pt, yolov5m.pt

- yolo-v5 실행
python .\detect.py --weights yolov5m.pt --source http://esp32-camera:81/stream
