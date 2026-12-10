# How to organize dependencies:

## Use provision

```yaml

provision:
  # ==========================================
  # SYSTEM PACKAGES
  # ==========================================
  - mode: system
    script: |
      #!/bin/bash
      set -euo pipefail

      PACKAGES=(
        git
        curl
        ca-certificates
        build-essential
        pkg-config
        libssl-dev
      )

      MISSING=()

      for package in "${PACKAGES[@]}"; do
        if ! dpkg-query -W -f='${Status}' "$package" 2>/dev/null |
             grep -q "install ok installed"; then
          MISSING+=("$package")
        fi
      done

      if [ "${#MISSING[@]}" -gt 0 ]; then
        apt-get update
        apt-get install -y "${MISSING[@]}"
      fi

  # ==========================================
  # USER TOOLCHAINS
  # ==========================================
  - mode: user
    script: |
      #!/bin/bash
      set -euo pipefail

      mkdir -p "$HOME/.local/bin"

      # ----------------------------------------
      # GO
      # ----------------------------------------

      GO_VERSION="1.25.5"
      GO_ARCH="$(uname -m)"

      case "$GO_ARCH" in
        x86_64) GO_ARCH="amd64" ;;
        aarch64) GO_ARCH="arm64" ;;
        *) echo "Unsupported architecture: $GO_ARCH"; exit 1 ;;
      esac

      GO_BASE="$HOME/.local/opt/go"
      GO_DIR="$GO_BASE/$GO_VERSION"

      if [ ! -x "$GO_DIR/bin/go" ]; then
        mkdir -p "$GO_DIR"
        TMP="$(mktemp -d)"
        trap 'rm -rf "$TMP"' EXIT

        curl -fsSL \
          "https://go.dev/dl/go${GO_VERSION}.linux-${GO_ARCH}.tar.gz" \
          -o "$TMP/go.tar.gz"

        tar -xzf "$TMP/go.tar.gz" \
          -C "$GO_DIR" \
          --strip-components=1
      fi

      ln -sfn "$GO_DIR" "$GO_BASE/current"

      # ----------------------------------------
      # RUST
      # ----------------------------------------

      if [ ! -x "$HOME/.cargo/bin/rustup" ]; then
        curl --proto '=https' --tlsv1.2 -sSf \
          https://sh.rustup.rs | sh -s -- -y
      fi

      if ! "$HOME/.cargo/bin/rustup" toolchain list |
           grep -q '^stable'; then
        "$HOME/.cargo/bin/rustup" toolchain install stable
      fi

      # Load Rust environment
      if [ -f "$HOME/.cargo/env" ]; then
        source "$HOME/.cargo/env"
      fi

      "$HOME/.cargo/bin/rustup" default stable

      # ----------------------------------------
      # DOTNET
      # ----------------------------------------

      DOTNET_ROOT="$HOME/.dotnet"
      DOTNET="$DOTNET_ROOT/dotnet"

      if [ ! -x "$DOTNET" ] ||
         ! "$DOTNET" --list-sdks 2>/dev/null |
           grep -q '^10\.0\.'; then

        curl -fsSL \
          https://dot.net/v1/dotnet-install.sh \
          -o "$HOME/.local/bin/dotnet-install.sh"

        bash "$HOME/.local/bin/dotnet-install.sh" \
          --channel 10.0 \
          --install-dir "$DOTNET_ROOT"
      fi

      # ----------------------------------------
      # BASH ENVIRONMENT
      # ----------------------------------------

      touch "$HOME/.bashrc"

      ENV_LINE='export PATH="$HOME/.local/opt/go/current/bin:$HOME/.cargo/bin:$HOME/.dotnet:$HOME/.dotnet/tools:$HOME/.local/bin:$PATH"'
      DOTNET_LINE='export DOTNET_ROOT="$HOME/.dotnet"'

      grep -Fqx "$ENV_LINE" "$HOME/.bashrc" ||
        echo "$ENV_LINE" >> "$HOME/.bashrc"

      grep -Fqx "$DOTNET_LINE" "$HOME/.bashrc" ||
        echo "$DOTNET_LINE" >> "$HOME/.bashrc"


```

## Using mise

```yaml

provision:
  # ==========================================
  # SYSTEM PACKAGES
  # ==========================================
  - mode: system
    script: |
      #!/bin/bash
      set -euo pipefail

      PACKAGES=(
        git
        curl
        ca-certificates
        build-essential
        pkg-config
        libssl-dev
      )

      MISSING=()

      for package in "${PACKAGES[@]}"; do
        if ! dpkg-query -W -f='${Status}' "$package" 2>/dev/null |
             grep -q "install ok installed"; then
          MISSING+=("$package")
        fi
      done

      if [ "${#MISSING[@]}" -gt 0 ]; then
        apt-get update
        apt-get install -y "${MISSING[@]}"
      fi

  # ==========================================
  # MISE
  # ==========================================
  - mode: user
    script: |
      #!/bin/bash
      set -euo pipefail

      MISE="$HOME/.local/bin/mise"

      # Install Mise if missing
      if [ ! -x "$MISE" ]; then
        curl -fsSL https://mise.run | sh
      fi

      # Configure global tool versions
      mkdir -p "$HOME/.config/mise"

      cat > "$HOME/.config/mise/config.toml" <<'EOF'
      [tools]
      go = "1.25.5"
      rust = "stable"
      dotnet = "10"
      EOF

      # Activate Mise in Bash
      touch "$HOME/.bashrc"

      MISE_LINE='eval "$("$HOME/.local/bin/mise" activate bash)"'

      grep -Fqx "$MISE_LINE" "$HOME/.bashrc" ||
        echo "$MISE_LINE" >> "$HOME/.bashrc"

      # Install configured toolchains
      "$MISE" install


```
Mise for zsh
```bash
echo 'eval "$($HOME/.local/bin/mise activate zsh)"' >> "$HOME/.zshrc"
```
