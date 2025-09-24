# Brain Tumor MRI Classification

## Projenin Amacı
Bu projenin amacı, beyin tümörü türlerini MRI görüntülerinden otomatik olarak sınıflandırabilen bir derin öğrenme modeli geliştirmektir.  
Model, glioma, meningioma, pituitary tümörleri ve tümör içermeyen beyin MR görüntülerini ayırt edebilmektedir.  

## Veri Seti Hakkında
- Kullanılan veri seti: [Brain Tumor MRI Dataset - Kaggle](https://www.kaggle.com/navoneel/brain-mri-images-for-brain-tumor-detection)
- Toplam veri: 3264 adet MRI görüntüsü
- Sınıflar:
  - Glioma Tumor
  - Meningioma Tumor
  - Pituitary Tumor
  - No Tumor
- Veri seti zaten Kaggle üzerinde bulunduğu için GitHub reponuza eklemeniz gerekmez.  

## Kullanılan Yöntemler
- **Model Mimarisi:** CNN (Convolutional Neural Network)  
  - 3 Conv2D + MaxPooling katmanı  
  - Flatten → Dense → Dropout → Softmax çıkışı
- **Veri Önişleme & Augmentation:**  
  - Görüntü boyutlandırma (224x224)  
  - Normalize (0-1)  
  - Rotation, Zoom, Flip, Width/Height Shift  
- **Eğitim:**  
  - Loss: categorical_crossentropy  
  - Optimizer: Adam  
  - Epoch: 10  
  - Batch Size: 32  
- **Değerlendirme:**  
  - Accuracy ve Loss grafikleri  
  - Confusion Matrix ve Classification Report  
  - Grad-CAM ile modelin dikkat ettiği bölgelerin görselleştirilmesi  

## Elde Edilen Sonuçlar
- Eğitim doğruluğu (Train Accuracy): ~97%  
- Doğrulama doğruluğu (Validation Accuracy): ~95%  
- Model, MRI görüntülerindeki tümör bölgelerini Grad-CAM ile doğru şekilde vurgulayabilmektedir.  

## Kaggle Notebook Linki
Proje notebook’u Kaggle üzerinde mevcuttur:  
https://www.kaggle.com/code/alisandkolu/notebook62651ff9db


