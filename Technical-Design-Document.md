Welcome to the IncrementalGame-Firebase Technical Design Document!

## Content Version History
***
 Time | Ver | Author | Changes

13-09-2021 | 0.1 | Irsyad |  Initial Document and Commit

19-11-2021 | 0.2 | Irsyad | Implement Firebase Storage and Analytics
***
# Introduction
Incremental Game merupakan sebuah game idle dimana player bisa klik sebuah koin untuk menambahkan koinnya. Lalu kita bisa membeli Resources untuk menambahkan penghasilan koin kita. Game ini implementasikan singleton, OOP dan juga menggunakan Firebase supaya kita bisa menyimpan progess kita secara local dan cloud. 

## Purpose and Objective
Incremental Game ditargetkan untuk pemain casual yang bisa dimainkan ketika pemain sedang bosan atau ingin mengisi sela aktifitas pemain. Tujuan utama dari game ini adalah untuk klik koin sampai cukup untuk membeli resources lalu kita ulang lagi proses tersebut.

## Project Scope
Game ini akan implementasikan fitur-fitur berikut :
* Player bisa klik koin dan akan menambah kepada total koin
* Auto Collect koin setiap detik
* Membeli Resource untuk menambah jumlah koin ketika diklik

***

# Technical Overview
## Target System Requirements
Platform/OS : Android 4.1 'Jelly Bean' API Level 16

RAM : 512MB

## Tools Used
* Unity Ver.2018.3.3f1
* Android SDK
* Firebase for Unity

## Engines and Middleware
Game ini dibuat dengan menggunakan Unity2D game Engine. 

## File Format
Assets | .png | Sprite for Coins and Bar

Code Script | .cs | Game Scripts

## Technical Code
Platform = Android Mobile

Programming Language = C#

***

# Technical Feature
## System Auto-Collect
Pada game, koin akan selalu auto collect setiap detik dengan jumlah yang sudah ditentukan. 

### Implementasi
Membuat variable untuk menampung persentasi untuk auto collect nya, lalu membuat function bernama CollectPerSecond() yang akan menyimpan output dari semua resource dan kemudian dikalikan dengan variable yang sebelumnya. Lalu output tadi akan dimasukkan ke dalam function AddGold(). Function CollectPerSecond() kemudian akan ditaruh di dalam function Update() dimana ada variable yang menampung DeltaTime.

## Creating Incremental Tap
Pada game player akan klik/tap layar dan kemudian koin akan bertambah setelah di tap. 

### Implementasi
Membuat function bernama CollectByTap() di dalam GameManager yang parameter nya berisi Posisi tap dan Transform. Di dalam function ini akan menyimpan output dari semua resource dan kemudian output tersebut akan dimasukkan ke dalam function AddGold(). Setelah itu membuat Class bernama TapArea yang akan memanggil function sebelumnya ketika kita tap layar koinnya.

## Unlock Resources
Di dalam game player bisa unlock resource baru, dimana resource setelah dibeli akan menambah jumlah increment coin.

### Implementasi
Membuat class baru bernama ResourceConfigs yang bersifat Array yang berisi data - data resources. Lalu kita membuat dua function yaitu UnlockResource() dan SetUnlocked(). UnlockResource akan unlock resource jika kondisinya memenuhi, lalu SetUnlocked() akan mengubah kondisi IsUnlocked dari resource menjadi true. 

## Achievement
Di dalam game player bisa unlock achievement berdasarkan dari aksi player (misal membeli sebuah resource).

### Implementasi
Membuat UI dari Achievement yang sederhana, kemudian kita membuat class baru bernama AchievementController yang akan ngemanage achievement. Jika kondisi memenuhi maka UI achievement akan muncul berdasarkan apa yang dilakukan.

***

# Technical Design
## Class Diagram
[https://imgur.com/a/5FE4S2O]

## Activity Diagram
[https://imgur.com/a/5FE4S2O]

***