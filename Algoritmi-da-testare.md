Testiamo solo algoritmi correspondence-based perché gli altri sono poco indicati per il nostro tipo di problemi. Estraendo un singolo vettore feature per point cloud, infatti difficilmente si potranno allineare point cloud con una sovrapposizione non totale, perché i due vettori corrispondenti saranno molto diversi. 

* Predator [https://github.com/prs-eth/OverlapPredator](https://github.com/prs-eth/OverlapPredator)
* 3DMatch: [https://github.com/andyzeng/3dmatch-toolbox](https://github.com/andyzeng/3dmatch-toolbox)
* ~~DeepVCP (sembra essere solo local)~~
* 3DFeat-Net: [https://github.com/yewzijian/3DFeatNet](https://github.com/yewzijian/3DFeatNet)
* PPFNet: [implementazione NON UFFICIALE](https://github.com/leoHeidel/PPFNet-tensorflow)
* Feature Metric Registration: [https://github.com/XiaoshuiHuang/fmr](https://github.com/XiaoshuiHuang/fmr)
* DCP (dicono che probabilmente non funzionerà su scene, ma solo su singoli oggetti, per via del numero di punti): [https://github.com/WangYueFt/dcp](https://github.com/WangYueFt/dcp)
* [3DSmoothNet](3DSmoothNet): [https://github.com/zgojcic/3DSmoothNet](https://github.com/zgojcic/3DSmoothNet)
* GenReg: [implementazione NON UFFICIALE](https://github.com/luciaschmid/GenReg)
* Fully-convolutional geometric feature: [https://github.com/chrischoy/FCGF](https://github.com/chrischoy/FCGF)
* RGM: [https://github.com/fukexue/RGM](https://github.com/fukexue/RGM)
* RPM-Net: [https://github.com/yewzijian/RPMNet](https://github.com/yewzijian/RPMNet)
* DeepGRM: ?
* PointGMM: [https://github.com/amirhertz/pointgmm](https://github.com/amirhertz/pointgmm)
* CorsNet: implementazione non trovata

Sugli ultimi cinque ho dei dubbi perché mostrano solo esperimenti su singoli oggetti, invece che su scene complesse.

Gli approcci che non siano end-to-end, verranno testati usando la distanza L2 e un kdtree per cercare le corrispondenze e TEASER++ e Fast Global Registration per stimare la trasformazione dalle corrispondenze (parametri da definire).