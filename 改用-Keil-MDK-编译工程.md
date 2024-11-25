如果需要使用 Keil MDK 环境编译和开发代码，可以参考本文进行转换，或者直接下载转好的 MDK 工程。

除了此项目，其它项目也可以参考此文进行转换。

1. 使用 STM32CubeMX 打开 Cube 工程，修改输出工程，由 Makefile 工程改为 MDK 工程，版本选择 V5 最新：

![02](https://github.com/dukelec/cdstep/assets/4454365/15c4f44c-a6ee-4202-b5b0-a0e5fb163fd0)

重新生成代码前，可以考虑删除 Cube 之前生成的相关代码，方便去除用不到的文件：

![01](https://github.com/dukelec/cdstep/assets/4454365/99f2be9b-ddb8-447a-8e76-e9734db52b6c)


2. 检查生成 MDK 工程后，和最初代码的改动情况：

![03](https://github.com/dukelec/cdstep/assets/4454365/d93c2fc8-f7b0-4e74-acfa-67b1e764cf70)

由于我们删掉了老代码，所以老代码中添加的用户代码也丢失了，通过 gitk 和 meld 对比工具恢复用户增加的代码：

![04](https://github.com/dukelec/cdstep/assets/4454365/4ca6a6c5-e063-4e86-b8b4-749fbcd23390)

恢复后，再次察看代码的改动情况：

![05](https://github.com/dukelec/cdstep/assets/4454365/1a243e00-858e-440a-b766-52c01b54d923)

3. 使用 Keil MDK 打开生成的 MDK 工程（本文使用的 MDK 版本为 V5.35）

先修改图中的 3 个地方，其中 ROM 地址是按照 fw 固件做的修改，如果是 bl 固件，则要填写 bl 的地址和范围：

![06](https://github.com/dukelec/cdstep/assets/4454365/2135a45a-eddb-49fa-8bc3-2ca0af867024)

然后修改下面 3 个地方，最后鼠标所指是增加头文件搜寻路径：

![07](https://github.com/dukelec/cdstep/assets/4454365/c0e372b3-e7b4-445e-80b8-85eb3f35dae9)

头文件搜寻路径添加后如下（从 usr 开始为手动添加，添加的路径斜线原本为 \，我统一修改为 /，可以不用修改）：

![08](https://github.com/dukelec/cdstep/assets/4454365/ba659fd2-089f-4413-a4d9-90e9b6ead812)

4. 接下来添加 c 代码，先建立一个组

![09](https://github.com/dukelec/cdstep/assets/4454365/dd5a3874-2abf-4d48-9d76-bda40c6dea77)

给组随便改个名字，然后开始添加 c 代码：

![10](https://github.com/dukelec/cdstep/assets/4454365/b2cf19b1-8c6a-4f73-9c4e-faabad84a6f3)

![11](https://github.com/dukelec/cdstep/assets/4454365/3dabf4cc-be49-4cdb-8d30-828befe98c6c)

添加完成后如下（此为 fw 例子，如果是 bl 固件，则参考 bl 的 Makefile 列出的 c 代码）：

![12](https://github.com/dukelec/cdstep/assets/4454365/df57da6a-46ce-4175-b485-cd929a2a226b)

5. 尝试编译，解决编译错误

直接屏蔽找不到的头文件：（最新代码已经默认去掉了这个头文件）

![13](https://github.com/dukelec/cdstep/assets/4454365/2748c498-001e-4bfa-97a1-bf672be68c3e)

SW_VER 没有定义（原本是 Makefile 传入的字符串），临时直接修改成一个字符串：

![14](https://github.com/dukelec/cdstep/assets/4454365/a324e09e-5103-4347-97fe-2e4253943962)

注释掉报错的 file 相关判断：（最新代码已经去掉了这些判断）

![15](https://github.com/dukelec/cdstep/assets/4454365/e5a50def-9643-4d3d-b480-3e8d7568ddb3)

end 是 gcc 连接脚本中定义的，改为 MDK 工程后就找不到了，先屏蔽掉：

![16](https://github.com/dukelec/cdstep/assets/4454365/a91e55b2-18a1-4d7f-8cbf-05a02efa10c9)

同时屏蔽掉 stack 检查的 init 和 check 函数调用：

![17](https://github.com/dukelec/cdstep/assets/4454365/5dfebc66-c803-4036-9cb2-19220d01935d)

删掉 int: 所在行，int 和 int32_t 重复，所以报错：

![18](https://github.com/dukelec/cdstep/assets/4454365/fb01daaa-111a-4851-a3b1-f4e6d8c81f86)

6. 编译通过

![19](https://github.com/dukelec/cdstep/assets/4454365/4323ea87-98bb-4852-b171-660b669ad9aa)

虽然编译通过，但是无法运行，调试发现死在首次调用 printf 打印，修改 printf 底层函数 _write 为 fputc 即可：

![20](https://github.com/dukelec/cdstep/assets/4454365/e1db31ac-3b78-4389-bbbf-df62deec5276)

至此，固件可以正常运行。

7. 已经转换好的 MDK 工程打包

基于此 git 库 24aa108 版本代码做转换操作，STM32CubeMX 版本为 6.11.0, STM32G0 MCU Package 固件版本 1.6.2

（建议使用和 Makefile 工程相同的固件库版本进行 MDK 工程转换操作，或者先通过 Cube 升级 Makefile 工程的固件库版本。）

打包下载（部分修改未提交至本地 git 库）：

[cdstep_mdk.zip](https://github.com/dukelec/cdstep/files/14827139/cdstep_mdk.zip)
