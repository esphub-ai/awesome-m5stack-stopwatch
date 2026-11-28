# Build ChronoTrace for M5Stack StopWatch from immutable upstream source.
if(NOT CMAKE_BUILD_EARLY_EXPANSION)
    include(FetchContent)
    FetchContent_Declare(chronotrace_src
        URL https://codeload.github.com/oliverxing2025/StopWatch-ChronoTrace/tar.gz/a4bacbd268f6491423841251260be8aebe89ae13
        URL_HASH SHA256=c5a5d1697b9397e0887f1184ff0b75cdc9239cde19ded9b6c29c0dffb603fc1f
        PATCH_COMMAND git apply --no-index --whitespace=nowarn "${CMAKE_CURRENT_LIST_DIR}/esphub.patch")
    FetchContent_GetProperties(chronotrace_src)
    if(NOT chronotrace_src_POPULATED)
        FetchContent_Populate(chronotrace_src)
    endif()

    set(demo "${chronotrace_src_SOURCE_DIR}/main")
    set(ioe_dir "${chronotrace_src_SOURCE_DIR}/components/M5IOE1")
    set(imu_dir "${chronotrace_src_SOURCE_DIR}/components/BMI270_BMM150_Sensor")

    set(sources
        "${demo}/main.c"
        "${demo}/animation_library.c"
        "${demo}/audio.cpp"
        "${demo}/battery.c"
        "${demo}/ble_setup.c"
        "${demo}/boot_logo.c"
        "${demo}/board.cpp"
        "${demo}/button.c"
        "${demo}/display.c"
        "${demo}/handwriting.c"
        "${demo}/imu.c"
        "${demo}/render.c"
        "${demo}/rtc_clock.c"
        "${demo}/sim.c"
        "${demo}/settings.c"
        "${demo}/shape_library.c"
        "${demo}/touch.cpp"
        "${demo}/ui_font.c"
        "${demo}/ui_font_source_han_20.c"
        "${demo}/ui_font_source_han_24.c"
        "${demo}/ui_font_source_han_48.c"
        "${demo}/ui_font_source_han_64.c"
        "${demo}/ui_font_source_han_serif_brand_24.c"
        "${demo}/ui_font_source_han_serif_brand_30.c"
        "${demo}/wifi_setup.c"
        "${demo}/weather.c"
        "${ioe_dir}/src/M5IOE1.cpp"
        "${imu_dir}/src/bmi270_bmm150.c"
        "${imu_dir}/src/BMI270_SensorAPI/bmi2_ois.c"
        "${imu_dir}/src/BMI270_SensorAPI/bmi2.c"
        "${imu_dir}/src/BMI270_SensorAPI/bmi270_context.c"
        "${imu_dir}/src/BMI270_SensorAPI/bmi270_dsd.c"
        "${imu_dir}/src/BMI270_SensorAPI/bmi270_legacy.c"
        "${imu_dir}/src/BMI270_SensorAPI/bmi270_maximum_fifo.c"
        "${imu_dir}/src/BMI270_SensorAPI/bmi270.c"
        "${imu_dir}/src/BMM150_SensorAPI/bmm150.c"
    )
    set_source_files_properties("${demo}/main.c" PROPERTIES COMPILE_DEFINITIONS "app_main=chronotrace_main")

    set(includes
        "${demo}"
        "${ioe_dir}/src"
        "${imu_dir}/include"
        "${imu_dir}/src/BMI270_SensorAPI"
        "${imu_dir}/src/BMM150_SensorAPI"
    )
endif()

idf_component_register(
    SRCS ${sources}
    PRIV_INCLUDE_DIRS ${includes}
    PRIV_REQUIRES
        eh_agent
        driver
        nvs_flash
        bt
        esp_event
        esp_http_server
        esp_http_client
        mbedtls
        esp_netif
        esp_wifi
        lwip
        json
        esp_timer
        esp_lcd
        esp_psram
        espressif__esp_lcd_co5300
        espressif__i2c_bus
        espressif__esp_codec_dev
)

if(NOT CMAKE_BUILD_EARLY_EXPANSION)
    target_compile_options(${COMPONENT_LIB} PRIVATE -O2 -ffast-math -Wno-stringop-truncation)
endif()
