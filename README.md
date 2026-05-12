# Reflection Publisher
## Tutorial A: Event-Driven Architecture
a. Berapa banyak data yang dikirim oleh program _publisher_ ke _message broker_ dalam satu kali _run_?

Dalam satu kali program dijalankan, _publisher_ mengirimkan 5 _event_ atau _message_ ke _message broker_ RabbitMQ. Hal ini dapat dilihat dari adanya lima pemanggilan fungsi ```publish_event()``` pada program.

Setiap _event_ berisi data ```UserCreatedEventMessage``` yang memiliki dua atribut, yaitu ```user_id``` dan ```user_name```. Data tersebut kemudian dikirim ke _queue_ dengan nama ```user_created```.

b. URL ```amqp://guest:guest@localhost:5672``` pada _publisher_ sama seperti pada _subscriber_, apa artinya?

URL tersebut menunjukkan bahwa _publisher_ dan _subscriber_ terhubung ke _message broker_ RabbitMQ yang sama. Dengan menggunakan alamat koneksi yang sama, _publisher_ dapat mengirim _event_ ke RabbitMQ dan _subscriber_ dapat menerima _event_ tersebut dari _queue_ yang sama.

Bagian ```amqp://``` menunjukkan protokol komunikasi yang digunakan, yaitu AMQP. ```guest:guest``` merupakan _username_ dan _password default_ RabbitMQ, sedangkan ```localhost:5672``` berarti RabbitMQ berjalan di komputer lokal dengan port default AMQP yaitu ```5672```.

Karena _publisher_ dan _subscriber_ menggunakan broker yang sama, maka event yang dikirim _publisher_ dapat diproses oleh _subscriber_ dalam arsitektur _event-driven_ ini.