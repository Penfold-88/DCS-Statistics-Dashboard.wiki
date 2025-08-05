# 🚀 Installation Options

* Docker _(Self Hosted)_ _[Docker Website](https://www.docker.com/)_
* Xampp _(Self Hosted)_ _[Xampp Website](https://www.apachefriends.org/download.html)_
* Shared Web Hosting $${\color{orange}(Not \space All \space \space Providers \space allow \space port \space forwarding)}$$


## 🔧 Prerequisites

* ✅ [DCSServerBot by Special K](https://github.com/Special-K-s-Flightsim-Bots/DCSServerBot/releases) with [REST API](https://github.com/Special-K-s-Flightsim-Bots/DCSServerBot/blob/master/plugins/restapi/README.md) enabled
* ✅ PHP 8.3+ web server OR Docker

## ☑️ Required PHP Extensions

We recommend you have all these extensions enabled to maximise the ability's of the website.

| Extension  | php.ini | Usage |
| ------------- | ------------- | ------------- |
| zip  | extension=zip  | Required for `Backup & update` to function  |
| curl | extension=curl  | Required for `API's` to function  |
| pdo_mysql | extension=pdo_mysql | Required for `Storage` to function if sql enabled |

## 🐳 Docker Installation

1. [Download Docker](https://www.docker.com/)
2. Install Docker
3. Clone the repository
```bash
git clone https://github.com/Penfold-88/DCS-Statistics-Website-Uploader.git
```
4. Enter The Directory
```bash
cd DCS-Statistics-Website-Uploader
```
5. Start with Docker (that's it!)
```bash
docker compose up -d
```

Access at http://localhost:8080
$${\color{orange}(Remember \space To \space Port \space Forward \space The \space Web \space Server\space Port)}$$

The Docker setup automatically:

* ✅ Creates all required directories
* ✅ Sets proper permissions
* ✅ Initializes the database
* ✅ Configures the web server
* ✅ No manual configuration needed!

## 💻 XAMPP Installation (Windows)

1. [Download XAMPP](https://www.apachefriends.org/download.html)
2. Install to its default location
3. To Improve Security This Step is recommended.
<img width="735" height="465" alt="image" src="https://github.com/user-attachments/assets/b2490343-0dd1-4f7f-92a2-ea7eb989613d" />

Use the mysqladmin command-line utility to alter the MySQL/MariaDB password, using the following syntax:
```bash
mysqladmin --user=root password "newpassword"
```
4. Delete The Contents of C:\xampp\htdocs
5. Upload all the files inside dcs-stats from your download.
Your structure should look like this:
<img width="688" height="613" alt="image" src="https://github.com/user-attachments/assets/6abf4b1e-90aa-4aaf-aeac-40d94e0761e8" />

6. Start Your Server & Enable The Services.

<img width="659" height="430" alt="image" src="https://github.com/user-attachments/assets/58552a5a-c25c-4b83-8aa8-5a9b51597af6" />

7. Access The Webpage with http://localhost/
$${\color{orange}(Remember \space To \space Port \space Forward \space The \space Web \space Server\space Port \space Port: 80)}$$

## 🌐 Shared Web Hosting

1. Download The Latest Release
2. Upload the contents of your dcs-stats folder to your desired hosting provider.
3. Access via http://yourdomain.com