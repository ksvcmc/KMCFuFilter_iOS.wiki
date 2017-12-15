
# 1. 美颜接口
 
   + **滤镜**

     ```java
     /**
          * 滤镜
          * @param 滤镜名称
          *
          */
         @property (nonatomic,strong) NSString* filterType;
     ```


   + **美白**

     ```java
     /**
          * 美白
          * @param colorLevel 取值范围为0-10
          */
         @property (nonatomic,assign) float colorLevel;
     ```

   + **磨皮**

     ```java
     /**
          * 磨皮
          * @param blurLevel 取值范围为0-6
          */
         @property (nonatomic,assign) float blurLevel;
     ```

   + **红润**

     ```java
     /**
          * 红润
          * @param redLevel // 红润 取值范围为0-10
          */
         @property (nonatomic,assign) float redLevel;
     ```

   + **瘦脸**

     ```java
     /**
          * 用以控制脸大小
          * @param cheekThinning // 瘦脸 （大于等于0的浮点数，0为关闭效果，1为默认效果，大于1为进一步增强效果）
          */
         @property (nonatomic,assign) float cheekThinning;
     ```

   + **大眼**

     ```java
     /**
          * 用以控制眼睛大小，
          * @param eyeEnlarging 大眼 （大于等于0的浮点数，0为关闭效果，1为默认效果，大于1为进一步增强效果）
          */
         @property (nonatomic,assign) float eyeEnlarging;
     ```

   + **脸型**

     ```java
     /**
          * 设置脸型
          * @param faceShape 美型  默认（3）、女神（0）、网红（1）、自然（2）
          */
        @property (nonatomic,assign) int faceShape;
     ```

     ```java
     /**
          * 设置脸型faceShapeLevel,用以控制变化到指定基础脸型的程度。
          * @param faceShapeLevel 脸型等级 用以控制变化到指定基础脸型的程度，取值范围为0-1.0, 0为无效果，即关闭美型，1为指定脸型
          */
         @property (nonatomic,assign) float faceShapeLevel;
     ```