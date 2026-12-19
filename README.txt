PARTY WORLD — GitHub Pages + Firebase Realtime Database

Энэ багцад:
- index.html — сайтын нүүр, өрөө үүсгэх/код оруулах, тоглоомын интерфэйс
- database.rules.json — эхний туршилтын Firebase дүрэм

ЧУХАЛ:
Олон хүн өөр өөр утаснаас нэг өрөөнд бодитоор холбогдохын тулд Firebase Realtime Database хэрэгтэй.
Энэ файл Firebase-ийн тохиргоогүй үед зөвхөн загвар байдлаар харагдана. Firebase config-оо хийхээс өмнө "бүрэн ажиллана" гэж үзэж болохгүй.

1) https://console.firebase.google.com/ руу орж Google account-аараа нэвтэр.
2) Add project дарж PARTY-WORLD нэртэй project үүсгэ.
3) Project settings > General > Your apps > Web app (</>) нэм.
4) Firebase-аас өгсөн firebaseConfig утгуудыг index.html доторх firebaseConfig хэсэгт хуулж солино:
   apiKey, authDomain, databaseURL, projectId, storageBucket, messagingSenderId, appId
5) Build > Realtime Database > Create Database үүсгэ.
6) Realtime Database > Rules хэсэгт database.rules.json доторх дүрмийг туршилтаар оруулж Publish дар.
   АНХААР: Энэ бол нээлттэй туршилтын дүрэм. Нууц мэдээлэл хадгалахгүй, олон нийтэд нээлттэй удаан ажиллуулахад тохиромжгүй.
7) GitHub repository үүсгээд index.html-ээ үндсэн хавтас (root) руу upload хийнэ.
8) Repository > Settings > Pages > Deploy from branch > main / (root) сонгоод Save.
9) Гарсан GitHub Pages линкээ найзууддаа явуул.

АЮУЛГҮЙ БАЙДАЛ:
Энэ анхны хувилбар нь тоглоомын прототип. Firebase rules нь нээлттэй тул хэн ч өрөөний өгөгдөл унших/өөрчлөх эрсдэлтэй. Олон нийтэд түгээхээс өмнө Firebase Authentication, сервер талын өрөөний зөвшөөрөл, spam хамгаалалт, өрөөний хугацаа дуусгах дүрэм нэмэх шаардлагатай.

ТОГЛООМЫН ТАЙЛБАР:
- Meme Battle: хүн бүр текст тайлбар илгээнэ (зураг оруулахгүй, эхний хувилбар).
- Truth or Dare: төхөөрөмж бүр дээр даалгавар санамсаргүй гарна.
- Crazy Quiz: асуулт ба сонголт; одоогийн прототип зөв хариулт/онооны серверийн шалгалтгүй.
- Secret Box: нэргүй текст илгээх; эхний хувилбарын moderation байхгүй.
- Random Wheel: тухайн төхөөрөмжид байгаа тоглогчдын жагсаалтаас эргүүлнэ.
- Who Am I?: дүр сонгож бусдаар таалгах жижиг prompt.
