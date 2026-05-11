README:
main.cpp: 程式入口，初始化硬體與調度器。
Agent.cpp / BlinkAgent.cpp: 負責處理 LED 閃爍或其他週期性任務。
CounterAgent.cpp: 負責數值處理或計時任務。
FREE_RTOS_KERNEL_SMP=1: 啟用 FreeRTOS 的核心 SMP 支援。
portSUPPORT_SMP=1: 啟用硬體接口的 SMP 支援。
pico_enable_stdio_usb: 已啟動 USB 輸出以便於 Serial Monitor 偵錯。
使用 VSCode 開啟 FreeRTOSSMP 資料夾。
編譯：透過 CMake 工具進行專案編譯（Generate & Build），生成 .elf 與 .uf2 檔案。
燒錄步驟：按住 Pico 板上的 BOOT 鍵不放。點擊 RST 鍵後放開。
將編譯完成的 FreeRTOSSMP.uf2 放入電腦辨識出的 RPI-RP2 磁碟機。
