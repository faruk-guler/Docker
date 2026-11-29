## 1. Windows Kurulumu ve WSL 2 Mimarisi

Windows, yapısı gereği Linux tabanlı konteynerleri doğrudan çalıştıramaz. Eskiden bu sorun **Hyper-V** üzerinde tam bir sanal makine kurularak çözülüyordu. Ancak bu yöntem hantal ve yavaştı.
Günümüzde Docker, Windows üzerinde **WSL 2 (Windows Subsystem for Linux 2)** mimarisini kullanır.

### Kurulum Adımları

1. [Docker Desktop for Windows](https://docs.docker.com/desktop/install/windows-install/)'u indirin.
2. Kurulum ekranında **"Use WSL 2 instead of Hyper-V"** seçeneğinin İŞARETLİ olduğundan emin olun (Önerilen).
3. Bilgisayarı yeniden başlatın.

### WSL 2 Detayları

WSL 2, Windows'un içine gömülü hafif bir gerçek Linux çekirdeğidir (Lightweight Utility VM). Docker Desktop kurulduğunda arka planda iki tane özel WSL dağıtımı (distro) oluşturur:

- `docker-desktop`: Docker motorunun konfigürasyonlarını tutar.
- `docker-desktop-data`: İndirdiğiniz imajların ve volumelerin bulunduğu devasa disktir (`ext4.vhdx` formatında).

*İleri Seviye Not:* Eğer `C:\` sürücünüz dolarsa, Docker Desktop ayarlarındaki "Virtual Disk Location" kısmından arayüzü kullanarak veya WSL komutlarıyla (`wsl --export` ve `wsl --import`) diski D:\ veya başka bir sürücüye kolayca taşıyabilirsiniz.

## 2. macOS Kurulumu ve Alternatifler

macOS de (Unix tabanlı olmasına rağmen) Linux çekirdek özelliklerine (cgroups, namespaces) doğrudan sahip değildir. Bu nedenle Docker Desktop for Mac arka planda hafif bir Linux VM çalıştırır (Eskiden HyperKit, şimdi Apple'ın yerel Virtualization Framework'ünü kullanır).

### Kurulum

1. [Docker Desktop for Mac](https://docs.docker.com/desktop/install/mac-install/)'i indirin (İşlemcinizin Intel mi yoksa Apple Silicon - M1/M2 mi olduğuna dikkat edin!).
2. Kurun ve çalıştırın.

### Mac için Hafif ve Ücretsiz Alternatif: Colima

Docker Desktop şirketler için belirli bir ölçeğin üzerinde ücretlidir ve bazen çok RAM tüketir. Mac üzerinde harika bir alternatif **Colima**'dır.

```bash
# Terminalden Colima kurulumu (Homebrew ile)
brew install colima docker docker-compose

# Arka planda Docker Daemon'u başlat (2 CPU, 4GB RAM ile)
colima start --cpu 2 --memory 4
```

Colima, komut satırı üzerinden Docker'ı sanki native (doğal) olarak çalışıyormuş gibi kullanmanızı sağlar ve çok daha hafiftir.
