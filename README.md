<img width="1887" height="942" alt="スクリーンショット 2026-11-26 125626" src="https://github.com/user-attachments/assets/9f0baff6-a54f-43cd-b0ca-8e4d344c784f" />

PMSM V1.1 · 电压驱动教学实验 说明文档
1. 概述
PMSM V1.1 是一个运行在浏览器中的永磁同步电机（PMSM）教学仿真工具，为单个 HTML 文件。它采用 12 槽 / 8 极 结构（极对数 p = 4），支持 SPMSM（表贴式） 与 IPMSM（内嵌式） 两种转子，四个实验共用同一套线性 d–q 电压驱动模型。界面支持简体中文、日本語、English、한국어，语言选择会保存在浏览器本地。
2. 运行环境
•	现代浏览器，需支持 ES Module 与 Canvas。
•	3D 展示依赖 three.js（通过 CDN 加载，需联网）和 WebGL。若 3D 无法加载，页面会给出提示，二维实验与图表仍可正常使用。
3. 数学模型与默认参数
参数	数值
极对数 p	4
定子电阻 Rₛ	0.35 Ω
永磁磁链 ψₘ	0.055 Wb
转动惯量 J	0.0025 kg·m²
粘性阻尼 B	0.0015 N·m·s/rad
SPMSM 电感	Ld = Lq = 2.6 mH
IPMSM 电感	Ld = 1.8 mH，Lq = 3.4 mH
•	电压方程：d、q 轴电压方程含速度电势项，由 d–q 电流与机械转速、机械角构成状态量。
•	转矩：Tₑ = 1.5·p·[ψₘ·iq + (Ld − Lq)·id·iq]，即永磁转矩与磁阻转矩之和。
•	机械方程：J·dω/dt = Tₑ − T负载 − B·ω。
•	数值方法：四阶龙格–库塔（RK4），步长 0.1 ms，每次”单步”推进 10 ms。
•	变换：幅值不变的 Clarke/Park 变换，零序为零，d–q 电流为峰值制。
4. 四种实验模式
4.1 同步关系观察
载入预设后以慢速从静止起动，观察转子 +d 轴、定子电流基波、电角与机械角之间的关系。稳态下若 d–q 电流近似恒定，则电流基波与转子的相对电角也近似恒定。这不是外加固定频率的同步捕获实验。
4.2 三相电流与旋转磁场
先在锁转子、固定 d–q 电压下观察电流建立：气隙基波会变化但不会持续旋转。再切换到”定子旋转电压”，比较 A–B–C 与 A–C–B 相序。“单相贡献”仅分解基波，不会断开任何相。
4.3 负载阶跃
载入预设并运行，待转速与电流接近稳态后施加负载阶跃，比较转速、电磁转矩、外部负载与功率。可选恒转矩或离心泵平方律（以 500 rpm 为基准，转向反转时转矩也反向）负载。请勿用固定频率模型的失步判据来判断本实验。
4.4 d–q 电流与 MTPA
在锁转子、固定 d–q 电压下建立工作点，逐渐减小 d 轴电压，比较实时电流点与同幅值的 MTPA 点。界面包含： - d–q 电流平面与等转矩线（黄点为实时电流，绿圈为同幅值最大正转矩点）； - 转矩–角度理论扫描曲线（总转矩、永磁转矩、磁阻转矩）。
参考电流圆与扫描幅值均不控制电机。
5. 控制面板说明
•	实验模式 / 载入预设：切换模式只改变说明与图表；点击”载入实验预设”才会重设条件并复位。
•	电机类型：SPMSM / IPMSM，更换后复位。
•	运行 / 暂停、单步 +10 ms、复位到静止：控制仿真进程。
•	播放速度：0.1×、0.25×、1×。
•	机械状态：自由转动或锁转子（锁转子时转速恒为 0，显示锁止反力矩，锁止约束不做功）。
•	电压激励：固定 d–q 电压（vd、vq 滑块，±24 V），或定子旋转电压（幅值、电频率 0.5–60 Hz、相序 A–B–C / A–C–B，切换相序时相位连续）。滑块即时生效，范围不是逆变器限幅。
•	外部负载：设置待施加负载后点击”施加负载阶跃”，图表上以橙色虚线标记施加时刻。
6. 3D 展示
•	可显示定子、绕组、转子铁芯与轴、永磁体，支持分解程度滑块与部件聚焦（仅改变显示）。
•	提供”轴向端视”和”斜视”视角，并可用鼠标旋转、缩放。
•	可选显示转子 +d / +q 轴、绕组电流箭头，以及气隙箭头（定子电流基波、永磁基波、示意合成或关闭）。
•	红蓝表示交替磁极；粉色 +d 轴沿基准 N 极，蓝色 +q 轴超前 22.5° 机械角。
7. 图表与读数
•	气隙基波展开：横轴为机械角，粉色虚线标记转子 +d 轴。定子波以 15 A 为显示参考，永磁波峰值取 1，纵轴不是以特斯拉计量的磁通密度。
•	三相电流：最近 0.15 s。
•	时域波形面板：转速、转矩分量与外部负载、d–q 电压、d–q 电流、三相电流、d–q 磁链，显示最近 5 s。
•	瞬时功率平衡：输入功率 = 铜耗 + 电感储能变化率 + 电磁转换功率；自由转动时，转换功率 = 动能变化率 + 外负载功率 + 阻尼损耗。电气、机械残差仅用于检查方程与符号，不衡量积分误差。
•	实时读数栏：时间、转速、机械角/电角、电流相对 +d 的电角、d–q 电压电流、三相电流、磁链、电磁转矩和外部负载。
8. 模型边界
•	电感与永磁磁链固定，不模拟饱和、铁耗、温升、逆变器、闭环控制或弱磁控制。
•	12 齿 / 8 极与 A/B/C 着色仅为基波示意，不是绕组接线表。
•	气隙箭头不表示局部磁场或磁力线。
•	若状态超出教学仿真范围（数值非有限、电流超过 1000 A 或转速过大），仿真将自动停机，需复位后继续。
9. 建议使用流程
1.	选择实验模式与电机类型。
2.	点击”载入实验预设”。
3.	以 0.25× 速度运行或单步观察。
4.	调整电压、负载或视图参数，对照图表与读数理解现象。
5.	随时”复位到静止”重新开始。
________________________________________
PMSM V1.1 · Voltage Drive Lab — Overview (English)
PMSM V1.1 is a single-file, browser-based teaching simulator for voltage-driven permanent-magnet synchronous motors. It models a 12-slot / 8-pole machine (p = 4) as either an SPMSM or an IPMSM, using a shared linear d–q model integrated with RK4 at 0.1 ms.
Four experiments: (1) observing synchronism, (2) three-phase currents and the rotating field, (3) load steps with constant or centrifugal-pump (square-law) torque, and (4) d–q currents and MTPA with torque contours and torque-angle sweeps.
Features: interactive 3D exploded view with component focus, air-gap fundamental plots, time traces over the last 5 s, an instantaneous power-balance check, and a UI in Simplified Chinese, Japanese, English and Korean.
Limits: constant inductance and magnet flux; no saturation, iron loss, heating, inverter, closed-loop or field-weakening control. Plots and arrows are illustrative, not field-line or winding-wiring diagrams.
