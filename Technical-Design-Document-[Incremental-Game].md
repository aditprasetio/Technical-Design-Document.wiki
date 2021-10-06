


# 1. Introduction
Incremental Game merupakan game kasual yang bertujuan untuk mengumpulkan koin sebanyak mungkin, game ini dimainkan dengan cara melakukan click atau tap tap secepat mungkin pada objek yang disediakan. Dalam game ini terdapat fitur upgrade resource yang bertujuan untuk memperbesar jumlah koin yang didapatkannya. Dalam game ini terdapat dua jenis penyimpanan, yang pertama penyimpanan local dalam perangakat tersebut. yang kedua penyimpanan yang memanfaatkan cloud dari firebase. 

## 1.1Purpose & Objective
Incremental Game ditunjukan untuk para pemain game kasual yang menyukai game super simple karna dalam game ini player hanya perlu melakukan clik atau tap secepat mungkin.

## 1.2Project Scope
* Auto-collect system
* Unlock resources & upgrade resources
* Achievement
* Local storage & cloud storage

# 2. Technical Overview
Dalam Poin kedua ini membahas mengenai technical yang digunakan dalam pengembangan game ini.

## 2.1Target System Requirements
* RAM: 512MB
* Platform/OS: Android 4.1 API level 16

## 2.2Tools Used
| User | Tool | Use |
|------|-------|-----|
| Programmer|  Unity| Version 2018.3.3f1| 
| Programmer| Java SDK|jdk.1.8.0_241 |
|Programmer |Android SDK |API level 29 |

## 2.3Engines & Middleware
Dalam Pembuatan game ini mengguakan Unity 2D game engine.

## 2.4File Format
|  |  |  |
|------|-------|-----|
| Assets|  .png| Gambar dalam game|
|Code script | 	.cs| script dalam game| 

## 2.5Technical Code
|  |  |  
|------|-------|
| Platform | Android Mobile|
| Programming language |	C# |


# 3. Technical Feature


## 3.1 Collecting Gold
Dalam game ini, pemain bertujuan mengumpulkan koin sebanyak mungkin.

### 3.1.1 Solution 1  
Dalam game object akan terdapat script untuk menghasilkan gold secara otomatis dalam setiap detiknya.

### 3.1.2 Solution 2
Terdapat script yang akan menambahkan gold jika pemain melakukan tap atau click pada object yang disediakan pada layar.

### 3.1.3 Selected Implementation
Dengan menggunakan kedua cara tersebut untuk melakukan collecting gold. Pemain dapat melakukan incremental Tap untuk menambah jumlah gold yang dimiliki dikarenakan hasil dari Auto-Collect jauh lebih rendah dibandingkan dengan nncremental tap.

## 3.2 Upgrade and Unlock Resources
Dalam game ini pemain dapat melakukan upgrade resources untuk menambah jumlah pendaatan gold yang dihasilkan tiap detiknya.

### 3.2.1 Upgrade Resources 
Dalam game object akan terdapat script untuk dapat menambahkan jumlah gold.

### 3.2.2 Unlock Resources
Dalam game object akan terdapat script untuk dapat menambahkan jumlah gold apabila resources baru telah terbuka.

### 3.2.3 Selected Implementation
Dengan menggunakan kedua cara tersebut untuk meningkat jumlah gold yang bisa didapatkan oleh pemain.

## 3.3 Achievement System
Reward yang pemain akan dapatkan  pada saat pemain telah mendapatkan Achievement.

### 3.3.1  Achievement Unlock
Menampilkan  pop-up message pada UI sebagai tanda bahwa player telah mendapatkan Achievement.

### 3.3.2 Selected Implementation
Untuk achievement system akan menggunakan UI sebagai medianya.

## 3.4 Save System
Proses data permainan pemain akan disimpan selama pemai memainkannya.

### 3.4.1 Local Storage
Membuat script yang dapat menyimpan data pemain ke dalam perangkat pemain

### 3.4.2 Cloud Storage
Membuat script yang dapat menyimpan data pemain dan terhubung dengan cloud storage firebase.

### 3.4.3 Selected Implementation
Dalam game ini akan dua tipe penyimpanan di mana data dapat tersimpan ke dalam local storage dan juga akan tersimpan ke dalam cloud storage firebase.

# 4Technical Design


## 4.1 Class Diagram
[class diagram](https://drive.google.com/file/d/1wUTF1EoIVg32k_vYhHSJP2wl9wy_6_dG/view?usp=sharing)

## 4.2 Activity Diagram
[Activity Diagram](https://drive.google.com/file/d/1TWyXgmf61bNPSZQGSs72RlbVx6G7KYoP/view?usp=sharing)

# 5. Administrative Data
content

## 5.1 Firebase
| Item | Value | Note |
|------|-------|-----|
| Project ID|dilo---incremental-game-8e5ef |Project ID firebase |
|Email |aditprasetio16@gmail.com |Email for firebase |
|Firebase Storage | gs://dilo---incremental-game-8e5ef.appspot.com|Database storage URL path |
|Package Name | com.dilo.incrementalgame | Android package|

# 6. Reusable Codes


## 6.1 Firebase 

### 6.1.1 Description
Modul yang digunakan untuk could save dan analitycs pada unity yang menggunakan firebase.
Modul ini terdiri dari class bernama AnalyticsManager.cs, dan UserDataManager.cs

### 6.1.2How to Use 
 class UserDataManager saling terhubung dengan class AnalyticsManager untuk menganalisis setiap 
perubahan yang dilakukan

# 7. Other Notes
