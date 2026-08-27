# OpenPanel Roku SDK (BrighterScript)

Analytics client OpenPanel untuk platform Roku, ditulis dalam **BrighterScript (`.bs`)** — superset dari BrightScript yang digunakan oleh [ropm](https://github.com/rokucommunity/ropm) dan [BrighterScript](https://github.com/rokucommunity/brighterscript).

Library ini mengirim event langsung ke **OpenPanel REST API** (`POST https://api.openpanel.dev/track`) karena `@openpanel/sdk` asli berbasis JavaScript dan **tidak bisa** berjalan di Roku (Roku menggunakan BrightScript, bukan Node.js).

Public API sengaja dibuat **sesuai dengan `@openpanel/sdk`** agar kamu yang sudah familiar dengan versi Node/Web tidak perlu belajar ulang.

---

## Daftar Isi

1. [Persyaratan](#1-persyaratan)
2. [Instalasi](#2-instalasi)
3. [Inisialisasi](#3-inisialisasi)
4. [Referensi API](#4-referensi-api)
   - [track](#track)
   - [identify](#identify)
   - [upsertGroup](#upsertgroup)
   - [setGroup / setGroups](#setgroup--setgroups)
   - [increment / decrement](#increment--decrement)
   - [revenue](#revenue)
   - [setGlobalProperties](#setglobalproperties)
   - [clear](#clear)
   - [getDeviceId / getSessionId](#getdeviceid--getsessionid)
5. [Contoh Lengkap](#5-contoh-lengkap)
6. [Penting: Jalankan di Task](#6-penting-jalankan-di-task)
7. [Beda dengan versi Node.js](#7-beda-dengan-versi-nodejs)
8. [Membungkus sebagai ropm package](#8-membungkus-sebagai-ropm-package)
9. [Troubleshooting](#9-troubleshooting)

---

## 1. Persyaratan

- Channel Roku (BrightScript / SceneGraph).
- Project menggunakan **BrighterScript** (compiler `brighterscript` / `bsc`) **atau** cukup compile `.bs` → `.brs` lalu masukkan ke project biasa.
- **Client ID & Client Secret** dari dashboard OpenPanel (menu *Settings → Clients*). `clientSecret` **wajib** untuk server-side event seperti dari Roku.
- Koneksi HTTPS keluar dari device Roku diizinkan.

---

## 2. Instalasi

### Opsi A — Copy langsung (paling simpel)

Letakkan `OpenPanel.bs` di folder `source/` project Roku kamu, misal:

```
source/
  OpenPanel.bs
  main.brs
```

BrighterScript akan meng-compile `OpenPanel.bs` menjadi `OpenPanel.brs` dan menyatukannya ke scope `source` global. Karena semua file di `source/` di-compile ke satu scope, **nama function dijamin unik** — `OpenPanel` sebagai class name tidak akan bentrok dengan function biasa, tapi pastikan tidak ada class lain bernama `OpenPanel`.

### Opsi B — Sebagai ropm package

Lihat [bagian #8](#8-membungkus-sebagai-ropm-package) untuk menjadikannya package `ropm` yang bisa di-`ropm install`.

---

## 3. Inisialisasi

```brightscript
op = new OpenPanel({
    clientId: "YOUR_CLIENT_ID",
    clientSecret: "YOUR_CLIENT_SECRET",
    ' apiUrl: "https://api.openpanel.dev",   ' default, ganti kalau self-host
    ' sdk: "ropm-openpanel",                 ' user-agent style header
    ' sdkVersion: "1.0.0",
    ' debug: true                            ' print response API ke console
})
```

| Opsi | Tipe | Default | Keterangan |
|------|------|---------|-----------|
| `clientId` | `string` | — (wajib) | Client ID aplikasi OpenPanel. |
| `clientSecret` | `string` | `""` | Wajib untuk server-side event. |
| `apiUrl` | `string` | `https://api.openpanel.dev` | Ganti jika self-host. |
| `sdk` | `string` | `ropm-openpanel` | Dikirim sebagai header `openpanel-sdk-name`. |
| `sdkVersion` | `string` | `1.0.0` | Dikirim sebagai header `openpanel-sdk-version`. |
| `debug` | `boolean` | `false` | Cetak response API ke debug console. |

`deviceId` akan otomatis dibuat (UUID v4) dan **disimpan di Registry** (`roRegistrySection "openpanel"`) sehingga tetap stabil walaupun channel di-restart. `sessionId` dibuat baru setiap inisialisasi instance.

---

## 4. Referensi API

> Semua method di bawah adalah **fire-and-forget** (return `void`), karena Roku BrightScript mengeksekusi network call secara blocking. Lihat [bagian #6](#6-penting-jalankan-di-task).

### track

Kirim event pelacakan.

```brightscript
op.track("app_opened", { screen: "home", isTrial: true })
```

| Param | Tipe | Keterangan |
|-------|------|-----------|
| `name` | `string` | Nama event (wajib). |
| `properties` | `object` (opsional) | Properti bebas. Kunci `profileId` & `groups` diperlakukan khusus (lihat bawah). |

- Jika `properties.profileId` diisi, ia dipakai sebagai `profileId` event (menimpa yang di-set via `identify`).
- Jika `properties.groups` diisi (array), digabung dengan grup yang sudah di-set via `setGroup`/`setGroups`.
- `globalProps` (lihat `setGlobalProperties`) otomatis digabung ke setiap event.

### identify

Buat/update profil user.

```brightscript
op.identify({
    profileId: "user-123",       ' wajib
    firstName: "Joe",
    lastName: "Doe",
    email: "joe@doe.com",
    avatar: "https://...",
    properties: { tier: "premium", plan: "pro" }
})
```

| Param | Tipe | Keterangan |
|-------|------|-----------|
| `profileId` | `string \| number` | Wajib. Menjadi user default untuk event berikutnya. |
| `firstName`, `lastName`, `email`, `avatar` | `string` | Opsional, field profil. |
| `properties` | `object` | Opsional, digabung dengan `globalProps`. |

> `identify` hanya mengirim request jika `profileId` ada **dan** ada minimal satu field lain. Jika hanya `profileId`, ia hanya menyimpan profil aktif tanpa request.

### upsertGroup

Buat/update grup (company/account level).

```brightscript
op.upsertGroup({
    id: "org_acme",
    type: "company",
    name: "Acme Inc",
    properties: { plan: "enterprise" }
})
```

### setGroup / setGroups

Tautkan user saat ini ke grup. Panggil **setelah** `identify`.

```brightscript
op.setGroup("org_acme")              ' satu grup
op.setGroups(["org_acme", "team_eng"]) ' banyak sekaligus
```

Setelah di-set, semua `track()` berikutnya otomatis menyertakan `groups` tersebut (sama seperti SDK Node).

### increment / decrement

Ubah properti numerik profil (naik/turun).

```brightscript
op.increment({ profileId: "user-123", property: "visits", value: 1 })
op.decrement({ profileId: "user-123", property: "credits", value: 1 })
```

| Param | Tipe | Keterangan |
|-------|------|-----------|
| `profileId` | `string \| number` | Opsional; default ke profil aktif dari `identify`. |
| `property` | `string` | Nama properti numerik. |
| `value` | `number` | Opsional; default `1`. |

### revenue

Lacak pendapatan sebagai event khusus `revenue`.

```brightscript
op.revenue(9.99, { plan: "pro", currency: "USD" })
```

Mengirim `track("revenue", { ..., __revenue: 9.99, __deviceId: "<deviceId>" })`, mencocokkan perilaku `@openpanel/sdk`.

### setGlobalProperties

Properti yang otomatis disertakan di **setiap** event.

```brightscript
op.setGlobalProperties({ app_version: "1.0.2", environment: "production" })
```

### clear

Reset state user (profileId, groups, deviceId, sessionId) di instance ini.

```brightscript
op.clear()
```

### getDeviceId / getSessionId

```brightscript
deviceId = op.getDeviceId()     ' string (dari Registry / response API)
sessionId = op.getSessionId()   ' string
```

---

## 5. Contoh Lengkap

```brightscript
' di dalam Task / atau source scope
sub RunUserInterface()
    screen = createObject("roSGScreen")
    port = createObject("roMessagePort")
    screen.setMessagePort(port)
    scene = screen.createScene("MainScene")
    screen.show()

    ' inisialisasi OpenPanel
    m.op = new OpenPanel({
        clientId: "YOUR_CLIENT_ID",
        clientSecret: "YOUR_CLIENT_SECRET",
        debug: true
    })

    m.op.setGlobalProperties({ app_version: "1.0.0" })
    m.op.identify({ profileId: "roku-001", email: "user@example.com" })
    m.op.setGroup("org_acme")
    m.op.track("app_launched", { channel: "rokutv" })
    m.op.increment({ profileId: "roku-001", property: "launches" })

    while true
        msg = wait(0, port)
        if type(msg) = "roSGScreenEvent"
            if msg.isScreenClosed() then return
        end if
    end while
end sub
```

---

## 6. Penting: Jalankan di Task

`roUrlTransfer.postFromString()` adalah **blocking** — ia menunggu response sebelum lanjut. Jika kamu memanggil method di atas dari **render thread** (mis. `init()` di dalam Scene/Node), UI akan freeze selama request berlangsung.

**Rekomendasi:** panggil tracking dari dalam **SceneGraph Task** (thread terpisah), lalu kirim hasil/state kembali ke Scene lewat `observer`/`msgPort` jika perlu.

Contoh struktur Task:

```brightscript
' components/AnalyticsTask.xml
<component name="AnalyticsTask" extends="Task">
    <script type="text/brightscript" uri="pkg:/components/AnalyticsTask.brs" />
    <interface>
        <field id="eventName" type="string" />
        <field id="eventProps" type="assocarray" />
        <field id="fire" type="boolean" onChange="onFire" />
    </interface>
</component>
```

```brightscript
' components/AnalyticsTask.brs
sub init()
    m.op = new OpenPanel({
        clientId: "YOUR_CLIENT_ID",
        clientSecret: "YOUR_CLIENT_SECRET"
    })
end sub

sub onFire()
    if m.top.eventName <> ""
        m.op.track(m.top.eventName, m.top.eventProps)
    end if
end sub
```

Lalu dari Scene:

```brightscript
m.analytics = createObject("roSGNode", "AnalyticsTask")
m.analytics.control = "RUN"
m.analytics.eventName = "button_clicked"
m.analytics.eventProps = { id: "subscribe" }
m.analytics.fire = true
```

> Catatan: `OpenPanel.bs` tetap bisa di-compile ke `source/` global dan diakses dari Task, karena Task memiliki akses ke scope `source` global.

---

## 7. Beda dengan versi Node.js

| Aspek | `@openpanel/sdk` (Node) | OpenPanel Roku (`.bs`) |
|-------|------------------------|------------------------|
| Runtime | Node.js / Browser | Roku BrightScript |
| Transport | `fetch` (async) | `roUrlTransfer.postFromString` (blocking) |
| Return type | `Promise<...>` | `void` (fire-and-forget) |
| `deviceId` | didapat dari response API | generate UUID + simpan di Registry, lalu update dari response |
| `sessionId` | dikelola SDK | dibuat per instance |
| Queue/`disabled`/`waitForProfile` | ada | tidak diimplementasikan (langsung kirim) |
| `alias()` | deprecated, no-op | tidak disertakan |
| `filter` / `debug` option | ada | hanya `debug` (print response) |

Method & bentuk payload **identik**, jadi migrasi logika tracking dari web ke Roku tinggal ganti sintaks panggilan.

---

## 8. Membungkus sebagai ropm package

Kalau ingin memakai helper ini di banyak project Roku, jadikan ropm package:

1. Buat folder package, misal `ropm-openpanel/`:
   ```
   ropm-openpanel/
     package.json
     source/
       OpenPanel.bs
   ```
2. `package.json`:
   ```json
   {
     "name": "ropm-openpanel",
     "version": "1.0.0",
     "keywords": ["ropm"],
     "ropm": {
       "packageRootDir": "."
     }
   }
   ```
   > `keywords: ["ropm"]` **wajib**, kalau tidak ropm akan mengabaikan package ini.
3. Publish ke npm: `npm publish`.
4. Di project Roku: `ropm install ropm-openpanel`.

ropm akan menyalin ke `source/roku_modules/ropmopenpanel/` dan **auto-prefix** semua nama function/class agar tidak bentrok dengan kode lain (mis. `OpenPanel` → tetap `OpenPanel` karena nama package jadi prefix `ropmopenpanel_` untuk function di dalamnya, tapi class name tidak di-prefix). Sesuai aturan ropm:
- Jangan hardcode path `pkg:/...` jika ingin di-rewrite; gunakan `"pkg:/" + "source/..."` agar tidak diubah.
- Function `Main`, `Init`, `OnKeyEvent`, `RunUserInterface`, `RunScreenSaver` **tidak** di-prefix.
- Jangan ubah isi folder `roku_modules` secara manual.

---

## 9. Troubleshooting

**Event tidak masuk ke dashboard**
- Pastikan `clientSecret` benar & client memiliki permission **write/root**.
- Cek `debug: true` — response API akan tercetak. Status `200`/`202` = sukses; `401` = secret salah.
- Pastikan device Roku punya akses internet & HTTPS tidak diblokir firewall.

**Error SSL / certificate**
- Helper sudah memanggil `setCertificatesFile("common:/certs/ca-bundle.crt")` + `enablePeerVerification(true)`. Jika gagal di device tertentu, pastikan firmware up-to-date, atau sesuaikan path sertifikat di `sendRequest`.

**UI lag / freeze**
- Pindahkan pemanggilan ke Task (lihat [bagian #6](#6-penting-jalankan-di-task)).

**deviceId berubah tiap restart**
- Pastikan `roRegistrySection` bisa write (channel memiliki akses Registry). Jika Registry diblokir, deviceId akan regenerate.

**Benturan nama function**
- Jika tidak pakai ropm, pastikan tidak ada class/function lain bernama `OpenPanel` di `source/` project.
