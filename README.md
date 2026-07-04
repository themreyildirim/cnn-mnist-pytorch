\# CNN Image Classification with PyTorch



Bu çalışmada PyTorch ile CNN modeli kullanılarak görüntü sınıflandırma yapılmıştır.



\## Dataset



Kullanılan veri seti: MNIST / FashionMNIST



Görüntüler 28x28 boyutunda ve grayscale formatındadır. Piksel değerleri önce 0-1 aralığına çekilmiş, ardından mean/std ile normalize edilmiştir.



\## İçerik



\- Veri yükleme

\- Transform işlemleri

\- CNN model mimarisi

\- Eğitim döngüsü

\- Loss ve accuracy grafikleri

\- Confusion matrix

\- Tekil görüntü tahmini



\## Çalıştırma



```bash
pip install torch torchvision matplotlib scikit-learn seaborn pillow
```

