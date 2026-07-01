#Ödev Tanımı: Reward Ensembles ve GRPO ile Model Optimizasyonu###1. Ödevin Temel AmacıBu çalışmanın amacı, **Reinforcement Learning (Pekiştirmeli Öğrenme)** yöntemlerinden biri olan **GRPO (Group Relative Policy Optimization)** algoritmasını kullanarak bir dil modelini (LLM) eğitmektir.

Temel odak noktası **"Reward Engineering" (Ödül Mühendisliği)** kavramıdır. Standart ödül fonksiyonlarına alternatifler tasarlayarak, farklı ödül mekanizmalarının modelin akıl yürütme (reasoning) yeteneği üzerindeki etkisini gözlemlemek ve en başarılı modelleri birleştirerek (merging) performansı maksimize etmektir.

---

###2. Teknik Gereksinimler####A. Kullanılacak Model (Base Model)* **Model:** `ytu-ce-cosmos/turkish-gpt2-large-750m-instruct-v0.1`
* **Link:** [HuggingFace Linki](https://huggingface.co/ytu-ce-cosmos/turkish-gpt2-large-750m-instruct-v0.1)
* **Neden:** Türkçe talimatları (instruct) takip edebilen, yönetilebilir boyutta (750M parametre) bir model.

####B. Veri Seti (Dataset)* **Kaynak:** `alibayram/turkish_mmlu`
* **Filtreleme Kriteri:** Veri seti içinden saf bilgi (tarih, genel kültür vb.) gerektiren sorular **değil**; mantıksal çıkarım, problem çözme ve analitik düşünme gerektiren konular seçilecektir (Örn: Matematik, Mantık, Fizik vb.).
* **Veri Boyutu:**
* **Eğitim (Train):** En az 1000 soru.
* **Test:** En az 500 soru.



---

###3. Uygulama Adımları (Methodology)####Adım 1: Standart Ödül Fonksiyonu (Baseline)GRPO'nun standart çalışma prensibine uygun ilk ödül fonksiyonu tasarlanacaktır. Bu fonksiyon iki bileşenden oluşur:

1. **Doğruluk (Accuracy):** Modelin verdiği cevabın doğru şık olup olmadığı.
2. **Format (Format Compliance):** Modelin çıktısının istenen `<düşünce>` ve `<cevap>` etiket yapısına uygunluğu.

####Adım 2: Alternatif Ödül TasarımıStandart fonksiyona ek olarak veya onun yerine geçecek **4 farklı özgün ödül fonksiyonu** tasarlanacaktır.

* *Örnek Fikirler (İpucu):* Düşünce zincirinin uzunluğunu ödüllendirme, XML taglerinin tutarlılığı, cevabın netliği, tekrara düşmemesi vb.

####Adım 3: Eğitim (Training)Toplamda **5 farklı model** eğitilecektir:

* 1 adet Standart Ödül Modeli.
* 4 adet Alternatif Ödül Modeli.

####Adım 4: Model Birleştirme (Merging)Eğitilen modeller performanslarına göre analiz edilecek ve en iyi sonuç veren modeller (Weight Merging veya Adapter Merging yöntemleriyle) birleştirilerek nihai bir "Ensemble Model" oluşturulacaktır.

####Adım 5: Karşılaştırma ve RaporlamaTüm modeller (5 tekil model + Merge edilmiş model) test seti üzerinde yarıştırılacaktır.

---

###4. Beklenen Çıktılar (Deliverables)Raporunuzda ve sunumunuzda aşağıdaki unsurların bulunması beklenmektedir:

1. **Karşılaştırma Tabloları:** Her bir ödül fonksiyonuyla eğitilen modelin doğruluk (accuracy) ve format başarısı.
2. **Görselleştirme:** Eğitim sırasındaki "Reward" ve "Loss" grafiklerinin karşılaştırılması.
3. **Analiz:** Hangi ödül fonksiyonunun modele nasıl bir davranış kazandırdığına dair yorumlar. (Örn: "X fonksiyonu modelin daha uzun düşünmesini sağladı ama doğruluğu düşürdü" gibi).

---

###Özet: Senden Ne İsteniyor?Kısaca; **"Ödül fonksiyonunu değiştirirsem modelin öğrenme şekli nasıl değişir?"** sorusuna bilimsel ve deneysel bir cevap arıyorsun. Sonunda da "En iyi parçaları birleştirip süper bir model yapabilir miyim?" denemesi yapacaksın.