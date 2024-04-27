# Proje 1 tanımı

## Laravel başlangıç ayarları

Issue: [Laravel başlangıç ayarları #8](https://laravel.com/docs/11.x/starter-kits#breeze-and-inertia)

Laravel Breeze ile ilk ayarlamalar yapılsın. React eklensin.

## Rol tabanlı bir yetkilendirme sistemi

Rol tabanlı bir yetkilendirme sistemi oluşturulsun. Bunnu için [spatie/laravel-permission](https://github.com/spatie/laravel-permission) kütüphanesi kullanılsun. Şu an en son stabil versiyonu 6.7.0.

Yaratılması gereken roller; 

* Admin

Admin, kullanıcıları, ürünleri ve katalogları düzenleyebilir

* Dealer

Dealer, Katalogları ve ürünleri görebilir.

Issue: [Rol tabanlı bir yetkilendirme sistemi oluşturulsun #2](https://github.com/5k1i/unalcomputer/issues/2)

## Model yapıları ve veritabanı tasarımı

**Kategori tablo tasarımı**

id,
name,
slug (Benzersiz)

**Ürün tablo tasarımı**

id,
name,
slug,
description, 
price,
stock_code,
quantity,
ask_for_price (Boolean) -> Bunun seçildiği durumlarda price girilemeyecek. Kullanıcılara fiyat sorması için bir bilgi gösterilecek.

Issue: [Model yapıları ve veritabanı tasarımı #9](https://github.com/5k1i/unalcomputer/issues/9)

## Kullanılacak UI kütüphaneleri

[React table](https://www.npmjs.com/package/react-table)
[React Pro Sidebar](https://www.npmjs.com/package/react-pro-sidebar)
[Tailwind CSS](https://tailwindcss.com/)