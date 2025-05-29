CDSTEP 简介
=======================================

![cdstep_v4](https://github.com/dukelec/cdstep/assets/4454365/cf569a14-4306-479e-83a4-cac3b9504ee0)


RS-485 插头型号: Molex 5264 (4 pin)

下载项目：
```
git clone --recursive https://github.com/dukelec/cdstep
```

## 协议

CDFOC 是一款 FOC 开源电机控制器，通过 RS485 接口进行通信。
 - 默认波特率：115200 bps
 - 最大速度：50 Mbps
 - 默认地址：0xfe

底层协议为CDBUS，帧格式如下：
```
src, dst, len, [payload], crc_l, crc_h
```

每帧包含一个 3 字节的帧头、一个可变长度的用户数据和一个 2 字节的 CRC（与 Modbus CRC 相同）。  
有关 CDBUS 协议的更多信息，请参阅：
 - https://cdbus.org/

Payload 采用 CDNET 协议进行编码，详细信息请参考：
 - [CDNET 协议中文版](https://github.com/dukelec/cdnet/wiki/CDNET-%E5%8D%8F%E8%AE%AE%E4%B8%AD%E6%96%87%E7%89%88)
 - [CDNET 协议简介及示范](https://github.com/dukelec/cdnet/wiki/CDNET-%E5%8D%8F%E8%AE%AE%E7%AE%80%E4%BB%8B%E5%8F%8A%E7%A4%BA%E8%8C%83)


## 工作框图

![block_diagram](https://github.com/dukelec/cdstep/assets/4454365/f7848bda-1890-4db6-85aa-756352d16730)


## 图形配置工具

CDBUS GUI Tool: https://github.com/dukelec/cdbus_gui

上电后，先往 `state` 写 1，然后往 `tc_pos` 写入目标位置 ，步进电机便会转动。

![cdbus_gui](https://github.com/dukelec/cdstep/assets/4454365/c026813b-37d2-49bc-9178-8e90db799024)


修改配置后，往 `save_conf` 写 1 保存配置到 flash。  
如果需要恢复默认配置，修改 `magic_code` 为其它值，保存到 flash，然后重新上电即可。

调试打印窗口：

![csa_list_show](https://github.com/dukelec/cdstep/assets/4454365/4c7863ce-67fa-4d88-8a92-7254a9627a87)


波形窗口：

![plot](https://github.com/dukelec/cdstep/assets/4454365/4ad6ba30-732f-492e-801e-aa4837a3ea9e)


波形细节、IAP 升级、数据导入导出（包含寄存器、log、波形）：

![iap_export](https://github.com/dukelec/cdstep/assets/4454365/431af61e-b3ac-4073-a8a2-f8a629e64f99)

