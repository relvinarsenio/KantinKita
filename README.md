<div align="center">

# Kantin Kita

**Pesan makanan kantin kampus lewat aplikasi Android.**

Dibangun dengan .NET 10 dan .NET MAUI.

<img src="docs/previews/canteen-home-light.png" width="30%" alt="Beranda Kantin Kita" />
<img src="docs/previews/canteen-menu-light.png" width="30%" alt="Menu kantin" />
<img src="docs/previews/amoled-home.png" width="30%" alt="Beranda dengan tema AMOLED" />

</div>

## Yang bisa dilakukan

| Jelajahi menu | Buat pesanan |
| --- | --- |
| Pilih kantin, cari hidangan, dan saring berdasarkan kategori. | Pilih varian, atur keranjang, lalu gunakan voucher. |
| Lihat detail hidangan, harga, dan pilihan tambahannya. | Pilih ambil sendiri, makan di meja, atau pengantaran. |

Profil, keranjang, preferensi, dan riwayat pesanan disimpan secara lokal. Struk
pesanan dapat dibagikan sebagai PDF di Android, dan tampilan mendukung tema terang
serta AMOLED.

> **Catatan:** Katalog, harga, rating, dan stok adalah data contoh. Pembayaran dan
> ketersediaan meja disimulasikan; aplikasi belum terhubung ke kantin atau penyedia
> pembayaran.

## Mulai

**Perlu:** .NET SDK 10, workload `maui-android`, Android SDK, dan JDK 21.

```sh
dotnet build -t:Run -f net10.0-android
```

Atau buka `KantinKita.slnx` di Visual Studio dan jalankan target Android.

## Tes

Proyek tes dapat dijalankan satu per satu tanpa emulator:

```sh
dotnet run --project Tests/KantinKita.Gestures.Tests.csproj
dotnet run --project Tests/ViewModels/KantinKita.ViewModels.Tests.csproj
dotnet run --project Tests/Notifications/KantinKita.Notifications.Tests.csproj
dotnet run --project Tests/Orders/KantinKita.Orders.Tests.csproj
dotnet run --project Tests/Session/KantinKita.Session.Tests.csproj
dotnet run --project Tests/Catalog/KantinKita.Catalog.Tests.csproj
dotnet run --project Tests/Choices/KantinKita.Choices.Tests.csproj
```

## Teknologi

- .NET MAUI untuk Android (`net10.0-android`)
- MVVM dan dependency injection
- `Preferences` dan `System.Text.Json` untuk penyimpanan lokal
- Ikon Microsoft Fluent System Icons di `ThirdParty/FluentSystemIcons`

## Catatan proyek

- [Katalog kantin](docs/canteen-catalog.md)
- [Alur pemenuhan pesanan](docs/fulfillment.md)
- [Struk dan riwayat pesanan](docs/order-receipts.md)
- [Profil lokal](docs/local-profile.md)
- [Validasi UI](docs/ui-validation.md)
