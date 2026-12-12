# Geçmişe dönme

restore : bir önceki commit den sonra bulamadığınız veya silemediğiniz bir hata yaptıysanız eğer önceki commite geri dönerek commit den sonra yaptığınız bütün değişiklikleri geri alabilirsiniz
*git restore giriş.txt* = giriş.txt doyasında son commit haline dön


git checkout + Hash : bu kod ile başka bir commit e gittiğimiz de eski commit silinmez ya geri dönersin yada yeni branch oluşturursun *git switch master* yazarsan ayada nereye girmek istiyorsan işte her şey olduğu gibi kalır ve geri dönersin yada bir değişiklik yaparsan eski commit de *git branch feat* ile yeni branch oluşturup yeniden onu da commitleyebilirsin


git reset + hash : önceki commitlerden hangisine dönersen ondan sonraki geenleri siler örneğin 6 commitin  ar 4 e döndün 5 ve 6 yı siler amam bu 5 ve 6 . commit de yapılan değişiklikler durur sadece orada commit yaptığın artık gözükmez içerik silinmez


git reset --hard + hash : bu sefer sadece commit olduğunu değil 5 ve 6 da yapılan içerikleri de tamamen siler

git revert + hash : örneğin son commit i revert edersek yeni bir commit eklemiş oluruz ama son commit de yapılan değişiklikleri silmiş oluruz örneğin 6. commit i revert ettik ve böyle bir commit oluştu 6. commit revert edildi diye ama artık 6. commit in içeriği yok ma bu bizim yaptığımız değişiklik 7. commit olarak kaydedildi

git diff: Dosyalarında yaptığın değişiklikleri, önceki hâliyle karşılaştırarak gösterir.

git diff HEAD : son commit e göre neleri değiştirdiğimi gösterir


git diff + 1.Hash +2.Hash : iki commit arası değişiklik için bu kod kullanılır çıktı olarak iki commit arasında hangi değişiklikler yapıldığını görebiliriz 

git diff master feat : yazarsak iki branch arası farklılıkları gösterir.