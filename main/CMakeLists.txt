set(srcs "main.c" "http_server.c")

idf_component_register(SRCS "${srcs}" INCLUDE_DIRS "."
PRIV_REQUIRES
        nvs_flash
        spiffs
		esp_timer
		esp_psram
		esp_wifi
        esp_http_server
		
)
