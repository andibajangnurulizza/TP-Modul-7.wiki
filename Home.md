Welcome to the TP-Modul-7 !
Nama : Andi Bajang Nurul Izza
NIM : 6706184134

1. Cara mengubah data class menjadi sebuah entity di room yaitu :
  a)Di paket basis data, temukan dan buka file SleepNight.kt.
  b)Buat kelas data SleepNight dengan parameter untuk ID, waktu mulai dan waktu selesai dalam milidetik dan sebuah peringkat numerik.
  c)Beri anotasi kelas data dengan @Entity, dan beri nama tabel daily_sleep_quality_table
  d)Identifikasi nightId sebagai kunci utama dengan memberi anotasi dengan @PrimaryKey, dan setel parameter autoGenerate menjadi true.
  e)Buat anotasi properti yang tersisa dengan @ColumnInfo dan sesuaikan namanya seperti ini. 
  kodingan:
	@Entity(tableName = "daily_sleep_quality_table")
	data class SleepNight(
		@PrimaryKey(autoGenerate = true)
		var nightId: Long = 0L,
		
		@ColumnInfo(name = "start_time_milli")
		val startTimeMilli: Long = System.currentTimeMillis(),
		
		@ColumnInfo(name = "end_time_milli")
		vae endTimeMilli: Long = startTimeMilli,
		
		@ColumnInfo(name = "quality_rating")
		var sleepQuality: Int = -1

2. Data Access Object (DAO), merupakan sebuah objek yang menyediakan sebuah interface yang abstrak dimana ditujukan untuk aplikasi yang berhubungan dengan database atau mekanisme dalam persistence. Ada 4 jenis anitasi DAO, yaitu:
   @Insert : room menghasilkan penerapan yang menyisipkan semua parameter ke database dalam satu kali transaksi
   @Update : memodifikasi kumpulan entitas yang ditentukan sebagai parameter dalam database
   @Delete : menghapus kumpulan entitas yang ditentukan sebagai parameter dari database
   @Query  : melakukan operasi baca/tulis pada database

3. Room database sebaiknya dibuat dengan Singleton. Apa itu Singleton?
Singleton adalah pembatasan penggunaan class menjadi sebuah instance pada sebuah aplikasi dan tidak perlu lagi membuat objek atau instansi berulang kali dalam tiap kelas

4. Contoh Kodingan viewModelFactory : 
	val viewModelFactory = SleepTrackerViewModelFactory(dataSource, application)

5. Coroutine adalah pola desain serentak yang dapat kita gunakan di android untuk menyederhanakan kode yang berjalan secara asinkron biasanya digunakan.
Dapat digunakan pada masalah :
  - mengelola tugas yang berjalan lama yang mungkin memblokir thread utama dan menyebabkan aplikasi mengalami freeze.
  - menyediakan keamanan utama, atau memanggil jaringan atau operasi disk yang aman dari thread utama.
  - Coroutine digunakan jika aplikasi kita merupakan aplikasi dengan system yang berulang

