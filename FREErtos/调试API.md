`uxTaskGetStackHighWaterMark` 
`ux` (无符号整数返回类型) + `Task` (任务) + `Get` (获取) + `StackHighWaterMark` (栈的高水位线)。

**核心一句话总结：它用来查询某个任务从运行至今，历史上“最少”还剩多少栈空间。**
### 一、 什么是“高水位线”？
想象一个水池，水面上涨代表任务使用了栈空间（比如调用函数、定义局部变量）。
*   **高水位线（High Water Mark）**就是记录水池历史上**最高涨到哪里**。
*   高水位线离水池边缘的距离，就是**历史上最极限时的剩余空间**。
*   如果这个距离变成 0，说明水溢出（栈溢出），系统就崩溃了。

---

### 二、 关键注意事项
1.  **返回值单位是“字（Word）”**：在 32 位的 STM32 中，1 字 = **4 字节（Byte）**。所以如果返回值是 50，说明还剩 200 字节。
2.  **宏开关**：必须在 `FreeRTOSConfig.h` 中把 `INCLUDE_uxTaskGetStackHighWaterMark` 设为 `1`，否则编译会报错。 ![[堆,栈空间查看.png]]
3.  **参数**：传入要检查的**任务句柄**。如果传入 `NULL`，则检查当前正在运行的这个任务自己。

---

### 三、 简单代码示例

这个例子展示了如何创建一个任务，并在任务内部监控它自己的栈剩余空间。

```c
#include "FreeRTOS.h"
#include "task.h"
#include <stdio.h>

// 任务函数声明
void vMonitorTask(void *pvParameters);

// 声明任务句柄
TaskHandle_t MonitorTaskHandle = NULL;

void main(void) {
    // ... 初始化硬件 ...

    // 创建任务，分配 128 个字（在32位系统上是 512 字节）的栈空间
    xTaskCreate(vMonitorTask, "Monitor", 128, NULL, 2, &MonitorTaskHandle);
    
    // 启动调度器
    vTaskStartScheduler();
}

void vMonitorTask(void *pvParameters) {
    // 定义一个稍微大一点的数组，故意消耗一些栈空间
    uint8_t dummy_buffer[50] = {0}; 
    
    for (;;) {
        // 稍微使用一下 dummy_buffer，防止被编译器优化掉
        dummy_buffer[0]++; 

        // 获取当前任务的高水位线（历史最小剩余栈空间）
        // 参数传入 NULL，代表查询当前正在运行的“自己”
        UBaseType_t uxHighWaterMark;
        uxHighWaterMark = uxTaskGetStackHighWaterMark(NULL);

        // 打印结果
        printf("当前任务历史最小剩余栈空间: %lu 字\n", (unsigned long)uxHighWaterMark);
        printf("换算成字节: %lu Byte\n\n", (unsigned long)uxHighWaterMark * 4);

        // 如果剩余空间少于 20 个字（80字节），发出警报！
        if (uxHighWaterMark < 20) {
            printf("⚠️ 警告：栈空间快见底了，有溢出风险！\n");
        }

        vTaskDelay(pdMS_TO_TICKS(1000)); // 延时 1 秒
    }
}
```

---

### 四、 工程实战中的用法（怎么用这玩意儿）

在复杂的项目里，我们通常会像你截图里那样，写一个**专门打印日志的任务（Log Task）**，让它每隔几秒去查一下所有重要任务的高水位线：

```c
void vLogTask(void *pvParameters) {
    for(;;) {
        // 查询各个任务的剩余栈空间
        UBaseType_t default_task_mark = uxTaskGetStackHighWaterMark(defaultTaskHandle);
        UBaseType_t led_task_mark = uxTaskGetStackHighWaterMark(LED_TaskHandle);

        printf("Default Task 剩余: %lu 字\n", (unsigned long)default_task_mark);
        printf("LED Task 剩余: %lu 字\n", (unsigned long)led_task_mark);
        
        osDelay(3000); // 每 3 秒打印一次
    }
}
```

**如何根据打印结果调整代码？**
1.  **发现某个任务返回 5**：极其危险，说明它刚才执行某个深层嵌套函数时，离栈底只剩 5 个字了。你应该去 `xTaskCreate` 时把这个任务的栈大小从 128 改到 256。
2.  **发现某个任务返回 4000**：说明你给了它 4096 个字的栈，但它根本用不完。你可以把它改小点，把 RAM 省下来给其他任务用（毕竟单片机 RAM 极其宝贵）。
3.  **查看某个函数的瞬间消耗**：如果你怀疑某个大函数吃栈，可以在调用该函数前查一次水位线，调用后再查一次，两者之差就是该函数消耗的栈空间。

图片中出现的 `xPortGetFreeHeapSize()` 
它的作用是**获取当前 FreeRTOS 堆（Heap）中剩余的空闲内存大小（单位：字节）**。



### 🎯 1. 它是干嘛的？
*   **返回值**：返回当前未被分配的堆内存总字节数（类型为 `size_t`）。
*   **命名规则**：
    *   `x`：表示返回值是一个具体的数值（`size_t` 类型的缩写）。
    *   `Port`：说明它是 FreeRTOS 移植层（Port）提供的功能。
    *   `GetFreeHeapSize`：获取空闲堆大小。

### 💡 2. 为什么它叫“全局内存余额”？
在 FreeRTOS 中，系统通常会从单片机的 RAM 中划出一块连续的内存区域（比如 10KB）作为 FreeRTOS 管理的“堆”。
当你调用 `pvPortMalloc()` 申请内存，或者创建任务、队列、信号量时（这些底层都会调用 `pvPortMalloc`），系统就会从这块区域里“扣钱”。
`xPortGetFreeHeapSize()` 就是去查一下这个账户里**还剩多少存款**。

### 🚀 3. 核心使用场景

#### 场景一：排查内存泄漏（极其重要）
还记得我之前强调的“发送端 `pvPortMalloc`，接收端必须 `vPortFree`”吗？
如果你写了这段代码，怎么验证到底有没有泄漏？
很简单，在按键按下的前后，或者在任务循环里打印一下这个值：
```c
// 假设你用串口打印
printf("当前空闲内存: %d 字节\n", xPortGetFreeHeapSize());
```
*   **正常情况**：按键按下去，发送任务申请内存（余额减少），接收任务处理完释放内存（余额恢复），数值会**上下波动，但总体保持稳定**。
*   **内存泄漏**：如果你按了几次按键，发现这个数值**一直在下降，再也回不到初始值**，说明接收端没调用 `vPortFree`，内存漏了！

#### 场景二：评估系统内存余量
在项目开发后期，你可以把这个值打印出来，看看系统跑起来之后还剩多少内存。如果只剩几十个字节，说明你的单片机 RAM 快被榨干了，随便再增加一个任务可能就会系统崩溃（`pvPortMalloc` 返回 `NULL`）。你得考虑换更大 RAM 的芯片，或者优化代码了。

### ⚠️ 4. 注意事项（坑点）

1.  **并非所有内存管理方案都支持**：
    FreeRTOS 有 `heap_1` 到 `heap_5` 五种内存管理方案（在 `FreeRTOSConfig.h` 或 `heap_x.c` 中配置）。
    *   `heap_1`：只分配不释放，这个函数能用，但数值只会一直降。
    *   `heap_2` / `heap_4` / `heap_5`：支持分配和释放，**用这个函数最准**。
    *   `heap_3`：直接封装了标准 C 库的 `malloc/free`。此时这个函数**通常不可用或不准**（因为标准库的内存管理是不透明的）。
2.  **它只代表“总余额”，不代表“能买得起大件”**：
    比如你账户里有 1000 字节的空闲内存，但它们是被切碎的（内存碎片化，比如有 10 块 100 字节的碎片）。此时你想用 `pvPortMalloc(500)` 申请一块连续的 500 字节内存，系统依然会告诉你余额不足（返回 `NULL`）。
    *   如果你想知道系统**历史上**空闲内存最少的时候是多少（用来评估最坏情况），你应该用 **`xPortGetMinimumEverFreeHeapSize()`**（最低水位线）。

