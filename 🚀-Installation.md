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
2. Install to its default location.