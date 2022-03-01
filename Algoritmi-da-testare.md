Testiamo solo algoritmo correspondence-based perché gli altri sono poco indicati per il nostro tipo di problemi. Estraendo un singolo vettore feature per point cloud, infatti difficilmente si potranno allineare point cloud con una sovrapposizione non totale, perché i due vettori corrispondenti saranno molto diversi. 

* 3DMatch
* ~~DeepVCP (sembra essere solo local)~~
* 3DFeat-Net
* PPFNet
* DCP (dicono che probabilmente non funzionerà su scene, ma solo su singoli oggetti, per via del numero di punti)
* 3DSmoothNet
* GenReg
* Fully-convolutional geometric feature
* RGM
* RPM-Net
* DeepGRM
* PointGMM
* CorsNet

Sugli ultimi cinque ho dei dubbi perché mostrano solo esperimenti su singoli oggetti, invece che su scene complesse.

Gli approcci che non siano end-to-end, verranno testati usando la distanza L2 e un kdtree per cercare le corrispondenze e TEASER++ e Fast Global Registration per stimare la trasformazione dalle corrispondenze (parametri da definire).