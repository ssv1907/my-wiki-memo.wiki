## Proxy Management Functions

Add these functions to `~/.bashrc` to toggle proxy settings:

```bash
cat << 'EOF' >> ~/.bashrc

setproxy() {
  export http_proxy="http://PROXY_HOST:PROXY_PORT"
  export https_proxy="http://PROXY_HOST:PROXY_PORT"
  export HTTP_PROXY="$http_proxy"
  export HTTPS_PROXY="$https_proxy"
  export no_proxy="localhost,127.0.0.1"
  export NO_PROXY="$no_proxy"
  echo "proxy on"
}

noproxy() {
  unset http_proxy https_proxy HTTP_PROXY HTTPS_PROXY no_proxy NO_PROXY
  echo "proxy off"
}
EOF
```

### Apply immediately
```bash
source ~/.bashrc  
```

### Use for everything except `apt`

```bash
setproxy    # Proxy ON
noproxy    # Proxy OFF
```

---

## Proxy for `apt` Functions
```bash
cat << 'EOF' >> /etc/apt/apt.conf.d/99proxy
Acquire::http::Proxy "http://PROXY_HOST:PROXY_PORT";
Acquire::https::Proxy "http://PROXY_HOST:PROXY_PORT";
EOF

```

### Check
```bash
cat /etc/apt/apt.conf.d/99proxy
```