## Terminalde temel kavramlar 

ls: içerisinde bulunduğumuz döküman ve klasörleri gösterir (list gibi)

pwd: hangi klasör de veya hangi konumda olduğunu gösterir (bilgisayarın içinde)
(C/Users/Masaüstü gibi)

cd(change director): bir klasör de bulunduğunu gösterir
(cd masaüstü yazarsan masaüstünde gibi davranırsın ve ona göre hareket eder)
- bunu yaptıktan sonra ls yazarsan masaüstündekileri sıralar

cd .. : bir önceki klasöre geri gel demek ( c/users/masaüstü deyken yaparsan user a döner )

clear: sayfayı temizler 

mkdir(make director):belirli bir kalasör seçin veya seçmeyin bulundugunuz konumda *mkdir proje* yazarsaniz bulunduğunuz konuma proje adında bir klasör oluşturur

touch : bulundugunuz konuma dosya oluşturur *touch not.txt* derseniz istediğiniz yerde not.txt adında bir metin dosyanız olur

rm(remove):dosyayı silme işini yapar *rm not.txt* yaparsak dosyayı kaldırırız
!!!! sadece dosyaları siler

rm -rf:klasörleri de silebilmeyi saglar 
*rm -rf proje* proje klasörünü siler

git: gitin yardım dökümantasyonunu gösterir

git --version : hangi versiyonuna sahip olduğuuzu gösterir 



### github da kullanmak içinkullanıcı adı ve mail ekleme 

*git config --global user.name"Ravza Koc"* ile yeni eklediğin commitlerde senin yaptıgını görmelerini sağlar 

*git congif user.name* ile ismin ne olduğunu kontrol edebilirsin

*git config --global user.email kocravza8@gmail.com* ile mail adresini kaydedebilirsin