# computer-vision-final-project-Face-recognition-


The project is mainly in Python code, which includes image processing steps and a face recognition program.

haarcascade_frontalface_alt2.xml is the basic model,you need to fix the path in the python code .

orl_faces.zip is the Face database, i rename and only use the s1 and s2 to test in this file.

the data file is the picture i ready for tarining--s1(1-4)&s2(1-4). so after training, use the picture in s1 and s2 will show the Corresponding ID.


project/
├── 09training_data.py      # 训练数据生成脚本
├── 10face_recognition.py   # 人脸识别脚本
├── data/
│   └── jm/                 # 训练图像数据文件夹
├── trainer/
│   └── trainer.yml         # 训练生成的模型文件
└── README.md               # 项目说明文档



method of application

1：Place the training images in the "data/jm/" folder.
2. Image naming format: [ID].[extension] (e.g., 1.jpg, 2.png)
3. Each ID represents one person. Use multiple images to improve the recognition accuracy.

Run the training script to generate the recognition model

After the training is completed, a trainer.yml file will be generated in the "trainer/" folder.

Run the recognition script to test face recognition



