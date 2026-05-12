# Reflection

a. Dalam satu kali run, program publisher akan mengirimkan 5 pesan ke message broker. Setiap pesan berisi string saling berbeda.

b. URL "amqp://guest:guest@localhost:5672" digunakan untuk menghubungkan program publisher dengan message broker menggunakan protokol AMQP. URL ini memiliki format yang serupa dengan database URL atau SSH URL, yang terdiri dari username, password, host, dan port. Dalam hal ini:
- "guest:guest" adalah username dan password yang digunakan untuk autentikasi dengan message broker. Dalam contoh ini, username dan password yang digunakan adalah "guest".
- "localhost:5672" adalah alamat dan port dari message broker yang akan dihubungkan. "localhost" merujuk pada komputer lokal tempat program publisher berjalan, dan "5672" adalah port default yang digunakan oleh RabbitMQ untuk komunikasi AMQP. Jadi, URL ini digunakan untuk menghubungkan program publisher dengan RabbitMQ yang berjalan di komputer lokal menggunakan username dan password "guest". URL ini juga digunakan dalam program subscriber untuk menghubungkan dengan message broker yang sama, sehingga kedua program dapat berkomunikasi melalui message broker tersebut.

# Running RabbitMQ
![Running RabbitMQ](./assets/images/running-rabbitmq.png)

# Running PubSub
![Running PubSub](./assets/images/running-pubsub.png)
Dalam gambar di atas, kita dapat melihat bahwa program publisher berhasil mengirimkan 5 pesan ke message broker, dan program subscriber berhasil menerima 5 pesan tersebut. Pesan-pesan yang dikirimkan oleh publisher tersebut diterima oleh subscriber dan ditampilkan di konsol. Hal ini menunjukkan bahwa komunikasi antara publisher dan subscriber melalui message broker berhasil dilakukan menggunakan protokol AMQP.

# Running Publisher only
![Running Publisher only](./assets/images/running-publisher-only.png)
Dalam gambar diatas dapat dilihat bahwa terdapat spikes dari dashboard rabbitmq, ini terjadi ketika kita menjalankan publisher saja tanpa subscriber, karena pesan-pesan yang dikirimkan oleh publisher tidak langsung diterima oleh subscriber, sehingga pesan-pesan tersebut menumpuk di message broker. Ketika kita menjalankan publisher, maka pesan-pesan tersebut akan dikirimkan ke message broker dan menumpuk di sana sampai subscriber dijalankan untuk menerima pesan-pesan tersebut. Oleh karena itu, ketika kita menjalankan publisher saja tanpa subscriber, maka akan terjadi spikes pada dashboard rabbitmq karena pesan-pesan yang dikirimkan oleh publisher menumpuk di message broker.
