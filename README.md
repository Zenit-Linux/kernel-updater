# kernel-updater

Zenit Linux kernel updater (only for Zenit Kernel). Napisany w Z#.

## Jak działa

1. Pobiera `config.toml` z `Zenit-Linux/Zenit-Kernel` (wersja jądra).
2. Porównuje ją z `uname -r` (porównanie jak `rpmvercmp`: `6.12.10` > `6.12.9`).
3. Jeśli jest nowsza, pobiera
   `https://github.com/Zenit-Linux/Zenit-Kernel/releases/download/<wersja>/Zenit-Kernel.rpm`.
4. Sprawdza RPM (poprawny plik, architektura, opcjonalnie `sha256` z config.toml),
   robi migawkę snappera i instaluje przez `zypper`.
5. Zapisuje zainstalowaną wersję w `/var/lib/zenit-kernel-updater/installed-version`,
   żeby przed restartem (gdy `uname -r` jeszcze pokazuje stare jądro) nie instalować w kółko tego samego.

## Użycie

```sh
zsi src/main.zsharp --check          # tylko sprawdź (kod 10 = jest aktualizacja)
zsi src/main.zsharp --dry-run        # pokaż plan, bez zmian
sudo zsi src/main.zsharp             # aktualizuj (pyta o potwierdzenie)
sudo zsi src/main.zsharp --yes --reboot
```

Binarka: `zsc build src/main.zsharp -o kernel-updater`.

| Opcja | Znaczenie |
|---|---|
| `-c, --check` | tylko sprawdź |
| `-y, --yes` | bez pytania |
| `-f, --force` | instaluj mimo że wersja wygląda na aktualną |
| `-n, --dry-run` | tryb próbny |
| `--allow-unsigned` | pozwól na niepodpisany RPM |
| `--no-snapshot` | bez migawki snappera |
| `--reboot` | restart po instalacji |
| `--config-url URL` | inny adres surowego `config.toml` |

## Format config.toml

Program szuka klucza `version` (także `kernel_version`, `kernel-version`, `release`, `tag`)
na najwyższym poziomie albo w tabeli pierwszego poziomu (np. `[kernel]`). Wartość musi być
w tym samym zapisie co `uname -r` (np. `6.12.5-zenit1`) i dokładnie taka sama jak nazwa
tagu wydania na GitHubie. Opcjonalnie `sha256` z sumą pliku `Zenit-Kernel.rpm`.

```toml
version = "6.12.5-zenit1"
sha256  = "…"
```

## Automatyczne sprawdzanie

```sh
sudo install -m755 kernel-updater /usr/local/bin/
sudo cp contrib/zenit-kernel-updater.{service,timer} /etc/systemd/system/
sudo systemctl enable --now zenit-kernel-updater.timer
```

## Ograniczenia

- Nie obsługuje systemów transakcyjnych (MicroOS/Aeon/Kalpa).
- Niepodpisany RPM wymaga `--allow-unsigned` (zypper inaczej odmówi).
