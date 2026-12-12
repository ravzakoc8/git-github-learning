# Git in 3 temel alanı vardır 

## Working Directory 
-bilgisayardaki proje dosyalarıdır.dosyaları burada oluşturur ve düzenleriz

git add

## Staging Area
-commit işlemine dahil etmek istediğin değişiklikleri burada hazırlarsın

git commit 

## Repository
-commit yaptığın değişiklikler Git geçmişine kaydedilir 

git push

## GitHub
-commitlerini internet üzerindeki uzak depoya gönderirsin 

-----------------------------------

git status : çalışacağın klasörün git durumunu gösterir 

-Untracked: git henüz bu du dosyayı takip etmiyor
-Unmodified: dosya takip ediliyor ama son comitten beri değişmedi
-Modified: dosyada değişiklik yapıldı
-Staged: değişiklik commit için hazırlandı
-on branch master : şuan ana branchin içindesiniz 
-not git derse *git init* ile klasörü git e hazırlarız

git init : git i başlat 
*bir klasör için bu işlemi yaparsak klasöre eklenen her şey repository içine koyulur*

ls -la: bulunduğumuz konumdaki gizli klasörleri gösterir (.git diye bir klasör çıkar karşımıza yapılan işleri buraya kaydeder commitleri branchleri vs.)

git add : değişiklikleri commit edilmek için hazırlık alanına gönderir
-*git add .*  yazarsan değiştirdiğin bütün dosyaları gönderir ama spesifik bir dosya göndermek istersen 
-*git add ReadMe* yazarsan sadece 
ReadMe dosyasını gönderir

git commit : hazırlık alanına gönderdiğimiz değişiklikleri gitin yerel geçmişine gönderir
git commit i tek başına yazamazsın yanına bir mesaj ile yazmak zorundasın örneğin
*git commit -m "created file"* gibi mesajsız kabul etmez
-bu mesajın altında bu işlemi terinald eyaptığımızda insertion ve deletion sayıları bize dosyanın içine kelme ve silme işlemlerimizi verir

-her commitin kendine ait bir hash i vardır ve bunların hepsi birbirinden farklıdır

git log:az önce bahsettiğim commitin hashini gösyeren kısım log un asıl görevi daha önce yaptıgımız commitleri göstermektir
çıktısında gördüğümüz şeyler şunlardır
- Commit mesajını (Add Git learning notes)
- Commit yapan kişiyi
- Commit tarihini
- Commit'in benzersiz kodunu (hash)

git commit -a " " : direkt ekle ve commitle anlamı taşır

loglar çok uzun olduğu zaman *(End)* kısmı çıkar "Q" tuşuna basarak çıkabiliriz yoksa yazı yazmaya izin vermz (terminalde)
 