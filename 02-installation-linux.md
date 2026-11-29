# Linux Docker Kurulum Rehberi:

Hedef: Debian 13 (Trixie) üzerinde Docker Engine + Swarm. Bu belge, konuşmadaki tüm paketleri "kur" ve "kurma" olarak ayırır ve her birinin ne olduğunu açıklar.

## Kısa özet

Swarm ve normal konteyner kullanımı için şu beş paket yeterlidir:

```bash
apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Docker'ın resmi Debian kurulum sayfası da tam seti bu beş paket olarak veriyor. Debian 13 (Trixie) resmen destekleniyor.

## KURULACAKLAR

| Paket | Ne olduğu |
| --- | --- |
| `docker-ce` | Docker Engine. Arka planda çalışan servis (daemon). **Docker Swarm de bunun içindedir**, ayrıca kurulum gerekmez. |
| `docker-ce-cli` | `docker` komut satırı aracı. |
| `containerd.io` | Konteynerleri gerçekten çalıştıran alt seviye ortam. Docker, runc ile birlikte bunu tek pakette getirir. |
| `docker-buildx-plugin` | Gelişmiş imaj derleme (`docker buildx`), çoklu platform desteği. |
| `docker-compose-plugin` | `docker compose` (Compose v2) komutu. Çoklu konteyner uygulamalarını yönetir. |

## KURULMAYACAKLAR (bu senaryo için gereksiz)

| Paket / araç | Ne olduğu | Neden kurulmaz |
| --- | --- | --- |
| `docker-ce-rootless-extras` | Docker'ı root olmadan, normal kullanıcı olarak çalıştırma araçları (`dockerd-rootless-setuptool.sh`). | Swarm rootless modda desteklenmez/sorunludur. Normal kullanımda gerekmez. |
| `uidmap`, `dbus-user-session` | Rootless Docker için gereken yardımcı paketler. | Sadece rootless mod kullanılacaksa gerekir. |
| `docker-model-plugin` | Docker Model Runner. `docker model` komutuyla yapay zeka (LLM) modellerini yerelde çalıştırır. | Swarm ve normal konteyner için gerekmez. Disk, RAM ve GPU tüketir. |
| `docker-sbx` | Docker Sandboxes (`sbx` aracı). AI kodlama ajanlarını (Claude Code, Codex vb.) izole microVM içinde çalıştırır. | Sadece AI ajanlarını izole çalıştırmak istiyorsanız. Debian 13'te çalıştığı doğrulanmadı, microVM için sanallaştırma desteği gerekebilir. |
| `docker.io` | Debian'ın kendi deposundaki, Debian ekibinin paketlediği Docker. | Resmi `docker-ce` ile çakışır. İkisi birlikte kurulmaz. |
| `docker-compose` (v1) | Eski, Python tabanlı Compose. Komut: `docker-compose` (tireli). | Bakımı sonlandırıldı. v2 (`docker compose`) kullanılır. |
| Docker Desktop | Grafik arayüzlü masaüstü uygulaması. | Sunucuda gerekmez, ayrı kurulumdur. |
| `--mirror` seçeneği (Aliyun, AzureChinaCloud) | `get.docker.com` betiğinin Çin yansıları. | Sizin için anlamsız. |

## KURULUM ADIMLARI

### 1. Çakışan paketleri kaldırın (varsa)

```bash
apt remove docker.io docker-compose docker-doc docker-buildx podman-docker containerd runc
```

### 2. Docker'ın resmi deposunu ekleyin

```bash
apt update
apt install ca-certificates curl
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc

tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

apt update
```

Debian 13'te `VERSION_CODENAME` değeri `trixie` olur.

### 3. Paketleri kurun

```bash
apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 4. Doğrulayın

```bash
systemctl status docker
docker run hello-world
docker compose version
```

## Alternatif: get.docker.com betiği

Betik depoyu kendisi ekler. Ancak **sürüm belirtmezseniz** şu paketleri de kurar: `docker-ce-rootless-extras` ve `docker-model-plugin` (`docker-sbx` yalnızca `SBX=1` ile gelir).

Sadece depoyu eklemesini, paketleri sizin seçmenizi istiyorsanız:

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh --dry-run        # önce ne yapacağını görün
sh get-docker.sh --setup-repo     # sadece depoyu ekler
apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Notlar:

- Betik depoyu `/etc/apt/sources.list.d/docker.list` dosyasına yazar. Yukarıdaki elle yöntemi de uyguladıysanız aynı depo iki kez tanımlanır, birini silin.
- `--setup-repo` bayrağını tek başına kullanın, yanına başka bayrak koymayın.
- Betik paketleri onay istemeden kurar ve servisi `systemctl enable --now` ile başlatıp açılışa ekler.
- Betiğin kendisi üretim ortamları için önerilmediğini belirtiyor.

## KURULUMDAN SONRA

### Swarm'ı başlatma

Kurulum Swarm'ı otomatik başlatmaz:

```bash
docker swarm init
# birden fazla ağ arayüzü varsa:
docker swarm init --advertise-addr <IP_ADRESI>
```

Diğer makineler `docker swarm join --token <TOKEN> <MANAGER_IP>:2377` ile katılır.

### Güvenlik duvarı (çok düğümlü Swarm için)

| Port | Amacı |
| --- | --- |
| 2377/tcp | Cluster yönetimi |
| 7946/tcp ve udp | Düğümler arası iletişim |
| 4789/udp | Overlay ağ trafiği |

### Önerilen: log boyutu sınırı

Varsayılanda konteyner logları sınırsız büyür ve diski doldurabilir. `/etc/docker/daemon.json` dosyası kurulumda oluşturulmaz, isterseniz siz oluşturun:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

Sonra `systemctl restart docker`. Ayar yalnızca yeni oluşturulan konteynerlere uygulanır. JSON hatalıysa Docker başlamaz, `journalctl -u docker -n 50` ile bakın.

### Kurulum Sonrası Kritik Güvenlik Ayarı: Root Olmadan Kullanım

Linux'ta `docker` komutları varsayılan olarak sadece `root` (veya `sudo`) yetkisiyle çalışır. Her seferinde `sudo docker...` yazmamak ve güvenliği sağlamak için kendi kullanıcınızı `docker` grubuna eklemelisiniz:

```bash
# Kendi kullanıcınızı docker grubuna ekleyin
sudo usermod -aG docker $USER

# Değişikliklerin aktif olması için oturumu kapatıp açın (veya şu komutu girin)
newgrp docker
```

---

### İsteğe bağlı ayarlar (`daemon.json`)

| Ayar | Ne işe yarar | Ne zaman |
| --- | --- | --- |
| `dns` | Konteynerlerin kullanacağı DNS sunucuları. | Konteynerde "Temporary failure in name resolution" gibi hatalar alırsanız. Şirket içi alan adlarını bozabilir. |
| `registry-mirrors` | İmajları Docker Hub yerine önce bir yansıdan çeker. | Pull limitine takılırsanız ya da kendi registry önbelleğiniz varsa. `mirror.example.com` sadece örnektir, gerçek adres yazın. |
| `data-root` | Docker verilerinin saklanacağı dizin. | Başka bir diske taşımak isterseniz. |
| `default-address-pools` | Docker ağlarının IP aralığı. | Başka bir ağla IP çakışması olursa. |

### Parametrelerin Anlamları

- **`log-driver` ve `log-opts`**: Docker konteyner logları diskte sonsuza kadar büyüyüp diski doldurmasın diye log rotasyonu (Rotation) yapar. Yukarıdaki örnekte: "Her bir log dosyası maksimum 50MB olsun ve en fazla 3 tane eski dosyayı tut, sonrasını sil" diyoruz. (Hayat kurtarır!)
- **`default-address-pools`**: Yeni Docker network'leri oluşturduğunuzda Docker rastgele IP blokları dağıtır (örn: 172.17.x.x). Eğer bu IP blokları şirket ağınızdaki VPN veya veritabanı IP'leri ile çakışıyorsa, Docker'ın kullanacağı havuzu buradan değiştirmelisiniz.
- **`insecure-registries`**: HTTPS sertifikası (SSL) olmayan özel depo adreslerinize bağlanmanızı sağlar (Bölüm 15'te değineceğiz).
- **`registry-mirrors`**: Docker Hub'a bağlanırken hız kazanmak (veya limitlere takılmamak) için Google'ın ayna (mirror) sunucularını kullanmanızı sağlar.
- **`bip` (Bridge IP):** Ana `docker0` bridge ağının sabit IP bloğunu belirler.
- **`mtu`**: Ağ paketlerinin maksimum boyutunu ayarlar. Kötü ağ yapılandırmalarında paket düşmelerini engeller.
- **`storage-driver`**: İmajların diske yazılma biçimidir. Modern sistemlerde (Linux, Windows WSL2 ve macOS VM dahil) standart ve önerilen varsayılan `overlay2`'dir. (`vfs` ise performans ve disk kullanımı açısından son çare/test sürücüsüdür).
- **`max-concurrent-downloads`**: `docker pull` yaparken aynı anda indirilecek maksimum katman (layer) sayısıdır. Bant genişliğini sınırlandırmak için kullanılır.
- **`metrics-addr`**: Prometheus gibi monitoring araçlarının Docker'ın iç metriklerini (CPU, RAM vb.) okuması için dışarıya bir port açar.
- **`experimental`**: Docker'ın henüz test aşamasındaki (yeni çıkan) komut setlerini kullanıma açar.

*Bu JSON dosyasını her güncellediğinizde, değişikliğin algılanması için Docker servisini yeniden başlatmanız (Linux'ta `sudo systemctl restart docker`) gerekir.*

---

### Kullanıcıyı docker grubuna ekleme (isteğe bağlı)

```bash
usermod -aG docker KULLANICI
```

Docker grubundaki kullanıcı fiilen root'a yakın yetki kazanır. Root ile çalışıyorsanız gerekmez.

## Dikkat edilecekler

- **Makinenin adı `rke2`.** RKE2 (Kubernetes) kuruluysa kendi containerd'sini getirir ve Docker'a ihtiyaç duymaz. Aynı makinede Docker çalıştırmak ağ ve containerd tarafında çakışma çıkarabilir. Docker için ayrı makine tercih edilir. Aynı işi Swarm ve Kubernetes ayrı ayrı yaptığı için ikisine birden ihtiyacınız olmayabilir.
- **Compose v1 yerine v2** kullanın: `docker-compose up` yerine `docker compose up`. Eski `docker-compose.yml` dosyaları aynen çalışır.
- **docker.io ile docker-ce birlikte kurulmaz.** Birinden diğerine geçerken önce eskisini kaldırın.
- **Tek makinede Swarm** de çalışır, ama asıl faydası birden fazla düğümle görünür. Tek makine ve birkaç konteyner için düz Docker + `docker compose` yeterli olabilir.

## Doğrulanamayanlar

Aşağıdakileri kaynaklarda doğrulayamadım, kurmadan önce kendiniz kontrol edin:

- `docker-sbx` paketinin Debian 13'te çalışıp çalışmadığı (Docker belgeleri Linux için Ubuntu'yu belirtiyor).
- `docker-sbx` için KVM/iç içe sanallaştırma gereksinimi.
- `docker-model-plugin` ve `docker-ce-rootless-extras` paketlerinin resmi kurulum sayfasında listelenmemesi. Betikte kurulduklarını gördüm, depoda olduklarını makinenizde `apt-cache policy PAKET_ADI` ile teyit edebilirsiniz.
