# 为了让matlab画图漂亮的工具包
Toolbox name : [FigTools](https://github.com/ThomasBeauduin/FigTools)

## Program sample
```s = tf('s');
G1 = 1/(s+1);
G2 = 2*(s+0.5)/(s+1)^2;
[y1,t1] = step(G1);
[y2,t2] = step(G2);

hfig = figure;
plot(t1,y1,'b-'); hold on;
plot(t2,y2,'r-');
xlabel('Time [s]');
ylabel('Position [m]');
legend('$G_1$','$G_2$');
title('Step response');
pfig = pubfig(hfig);
pfig.LegendLoc = 'best';
%expfig('plot/step','-pdf','-emf','-png');
```
## 安装方式
For Win：从github上直接下载压缩包
For Linux: git clone <url>

在matlab中的**添加设置路径(set path)**中添加**src**文件夹
![image](https://user-images.githubusercontent.com/125642743/219880671-9be7d654-b8b2-46b9-bec3-38a8a1abaa41.png)

![image](https://user-images.githubusercontent.com/125642743/219880715-03538fe1-b4ee-459f-a57e-3f44564a2f41.png)


