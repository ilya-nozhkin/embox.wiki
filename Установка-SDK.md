SDK для ESP8266:
```
$ cd /opt/Espressif
$ mkdir ESP8266_SDK
$ cd ESP8266_SDK
$ wget http://bbs.espressif.com/download/file.php?id=72 -O esp_iot_sdk_v0.9.3_14_11_21.zip
$ wget http://bbs.espressif.com/download/file.php?id=73 -O esp_iot_sdk_v0.9.3_14_11_21_patch1.zip
$ unzip esp_iot_sdk_v0.9.3_14_11_21.zip && rm esp_iot_sdk_v0.9.3_14_11_21.zip
$ rm esp_iot_sdk_v0.9.3/lib/libpp.a
$ unzip esp_iot_sdk_v0.9.3_14_11_21_patch1.zip && rm esp_iot_sdk_v0.9.3_14_11_21_patch1.zip
$ mv esp_iot_sdk_v0.9.3/* . && rm -r esp_iot_sdk_v0.9.3/
```

Библиотеки libc, libhal и заголовочные файлы:
```
$ cd /opt/Espressif/ESP8266_SDK
$ wget -O lib/libc.a https://github.com/esp8266/esp8266-wiki/raw/master/libs/libc.a
$ wget -O lib/libhal.a https://github.com/esp8266/esp8266-wiki/raw/master/libs/libhal.a
$ wget -O include.tgz https://github.com/esp8266/esp8266-wiki/raw/master/include.tgz
$ tar -xvzf include.tgz && rm include.tgz
```