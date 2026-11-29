在STM32 HAL库中，以 `CpltCallback`（Complete Callback）为后缀的函数，构成了异步通信（中断/DMA）的“完成事件”处理框架。它们的触发时机是**一次数据传输或转换过程彻底结束**。

### 📡 按外设分类的常用 `CpltCallback`

以下是不同外设在中断或DMA模式下最常用的完成回调函数。

**UART / USART（串口）**
*   `HAL_UART_TxCpltCallback`：发送完成，一帧数据全部发送完毕。
*   `HAL_UART_RxCpltCallback`：接收完成，指定长度的数据接收完毕，常用于解析协议帧。
*   `HAL_UART_TxRxCpltCallback`：发送与接收**同时完成**（在 `HAL_UART_TransmitReceive_IT/DMA` 下触发）。

**I2C（集成电路总线）**
*   `HAL_I2C_MasterTxCpltCallback`：主机发送完成，你图片中函数的“发送”版本。
*   `HAL_I2C_MasterRxCpltCallback`：主机接收完成，你图片中的函数，常用于读取传感器数据。
*   `HAL_I2C_SlaveTxCpltCallback` / `HAL_I2C_SlaveRxCpltCallback`：从机模式下发送/接收完成。
*   `HAL_I2C_MemTxCpltCallback` / `HAL_I2C_MemRxCpltCallback`：读写**存储器**（如EEPROM）完成，对应 `HAL_I2C_Mem_Write/Read_IT` 等函数。

**SPI（串行外设接口）**
*   `HAL_SPI_TxCpltCallback`：发送完成。
*   `HAL_SPI_RxCpltCallback`：接收完成。
*   `HAL_SPI_TxRxCpltCallback`：全双工模式下，**发送和接收同时完成**（最常用）。

**ADC（模数转换器）**
*   `HAL_ADC_ConvCpltCallback`：**规则组**转换完成，一轮扫描或单次转换结束。
*   `HAL_ADC_ConvHalfCpltCallback`：规则组**半完成**，常用于DMA双缓冲，处理前半段数据时，DMA可继续搬运后半段。
*   `HAL_ADC_LevelOutOfWindowCallback`：**模拟看门狗**触发，转换值超出预设的阈值窗口。

**TIM（定时器）**
*   `HAL_TIM_PeriodElapsedCallback`：**更新事件**（溢出/周期结束），实现定时中断的核心。
*   `HAL_TIM_IC_CaptureCallback`：**输入捕获**完成，捕获到指定边沿，用于测量频率、脉宽等。
*   `HAL_TIM_OC_DelayElapsedCallback`：**输出比较**匹配，比较值达到，可生成特定波形或延时。
*   `HAL_TIM_TriggerCallback`：**触发事件**回调，用于定时器级联或外部触发。

**CAN（控制器局域网）**
*   `HAL_CAN_TxCpltCallback`：报文发送成功完成。
*   `HAL_CAN_RxCpltCallback`：成功接收到一帧报文并存入FIFO。

**DMA（直接存储器访问）**
*   `HAL_DMA_XferCpltCallback` / `HAL_DMA_TxCpltCallback`：DMA搬运完成，这是最底层的完成通知，外设的 `CpltCallback` 通常由它间接引发。

---

### 🔗 配套概念：`HalfCplt` 与 `ErrorCallback`

在理解 `CpltCallback` 时，通常会关联另外两类回调：

*   **`HalfCpltCallback`（半完成）**：当传输/转换进度达到**一半**时触发（如 `HAL_UART_TxHalfCpltCallback`、`HAL_ADC_ConvHalfCpltCallback`）。这是实现**双缓冲（Ping-Pong）** 的关键，让你在DMA处理后半段数据时，能安全地处理前半段数据，避免数据覆盖。
*   **`ErrorCallback`**：通信过程中检测到错误（如I2C的NACK、SPI的溢出、UART的帧错误）时触发，是保证系统健壮性的最后防线。

### 💡 核心设计模式：弱符号与按需重写

所有这些 `CpltCallback` 在HAL库中都被定义为 `__weak` 函数，函数体为空。你只需要在用户代码（如 `main.c` 的 `/* USER CODE BEGIN 4 */` 区域）中**以完全相同的函数名重新实现它**，编译链接时，你的版本就会自动“覆盖”库中的空版本。

这种设计允许你按需重写，未使用的回调不会增加代码体积。同时，**务必在回调函数开头通过 `if (hxx->Instance == XXX)` 判断句柄**，因为在同一种外设（如多个UART）共用回调时，这是区分事件来源的唯一方式。