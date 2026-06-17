---
name: cf-tunnel-xray-checklist
category: proxy-tunnel
description: Cloudflare Tunnel + Xray 節點檢查清單
---

# Cloudflare Tunnel + Xray 節點檢查清單

## 1. 三處必須一致

| 項目 | Xray (`xr.json`) | Tunnel (`config.yml`) | 節點鏈接 | ☐ |
|------|------------------|----------------------|---------|---|
| **path** | `/xxx`（以 `/` 開頭） | `/xxx`（與 Xray 完全一致） | `%2Fxxx`（URL 編碼） | ☐ |
| **port** | `3399`（自定義端口） | `http://localhost:3399` | `443`（Cloudflare 入口） | ☐ |
| **hostname** | — | `whylink.moggy.ccwu.cc` | `sni=whylink.moggy.ccwu.cc` | ☐ |

## 2. Xray (`xr.json`) 必填項目

| 項目 | 正確值 | 說明 | ☐ |
|------|--------|------|---|
| `inbounds[].port` | 自定義端口 | 與 Tunnel `service` 的端口一致 | ☐ |
| `inbounds[].streamSettings.network` | `"ws"` | WebSocket 傳輸協議 | ☐ |
| `inbounds[].streamSettings.security` | `"none"` | 本地不啟用 TLS（Cloudflare 已處理） | ☐ |
| `inbounds[].streamSettings.wsSettings.path` | `/xxx` | 必須以 `/` 開頭，與 Tunnel `path` 一致 | ☐ |

## 3. Tunnel (`config.yml`) 必填項目

| 項目 | 正確值 | 說明 | ☐ |
|------|--------|------|---|
| `ingress[].hostname` | 域名 | 與節點鏈接 `sni` 和 `host` 一致 | ☐ |
| `ingress[].service` | `http://localhost:<port>` | 端口與 Xray `port` 一致 | ☐ |
| `ingress[].originRequest.noTLSVerify` | `true` | 防呆機制，保留無害 | ☐ |
| `ingress[].path` | `/xxx`（可選） | 與 Xray 一致；若域名專供節點可省略 | ☐ |

## 4. 節點鏈接必填參數

| 參數 | 正確值 | 說明 | ☐ |
|------|--------|------|---|
| `path` | `%2Fxxx` | `/` 改為 `%2F`，其餘與 Xray/Tunnel 一致 | ☐ |
| `port` | `443` | Cloudflare 入口端口，固定 | ☐ |
| `sni` | 域名 | 與 Tunnel `hostname` 一致 | ☐ |
| `host` | 域名 | 與 Tunnel `hostname` 一致 | ☐ |
| `type` | `ws` | WebSocket 傳輸 | ☐ |
| `security` | `tls` | Cloudflare 入口啟用 TLS | ☐ |

## 5. 修改後必須重啟

| 服務 | 命令 | ☐ |
|------|------|---|
| Xray | `pkill -9 xray` → 重啟 | ☐ |
| Tunnel | `pkill cloudflared` → 重啟 | ☐ |

## 6. 技術補充

- **`noTLSVerify: true`**：保留無害，可作為未來 Xray 啟用 TLS 時的防呆
- **Tunnel `path` 可選**：若域名專供節點使用，可省略 Tunnel `path`，由 Xray `wsSettings.path` 過濾即可
- **架構邏輯**：客戶端 → TLS 443 → Cloudflare 邊緣 → Tunnel → HTTP/WS 本地端口 → Xray（無 TLS）

---

## 7. Reality 必填項目

| 項目 | 正確值 | 說明 | ☐ |
|------|--------|------|---|
| `port` | `443`（或自定義） | 建議 443 避免 ISP 限速 | ☐ |
| `dest` | `完整域名:443` | 必須是完整域名（如 `www.apple.com:443`） | ☐ |
| `serverNames` | 與 `dest` 域名一致 | 必須與 `dest` 的域名相同 | ☐ |
| `fingerprint` | `chrome` | 模擬瀏覽器指紋 | ☐ |
| `privateKey` | 由 `xray x25519` 生成 | 43 位 base64 字串 | ☐ |
| `publicKey` | 由 `xray x25519` 生成 | 必須與 `privateKey` 配對 | ☐ |
| `shortIds` | 16 位 hex 字元 | 如 `da0bd2b607f30b47` | ☐ |

**⚠️ 重要：publicKey 必須由 privateKey 生成**

```bash
# 生成配對的 key 對
echo '你的privateKey' | /path/to/xray x25519

# 輸出格式：
# PrivateKey: xxx
# Password (PublicKey): yyy
# Hash32: zzz
```

**不要手動寫 publicKey，必須用 xray x25519 生成配對的 key！**

---

## ⚠️ 關鍵陷阱

### 1. Reality public key 必須從 private key 生成

**常見錯誤**：直接複製/手動修改 private key 後，沒有重新生成 public key，導致 Reality 無法連接。

**驗證方法**：
```bash
# 生成正確的 public key
echo '<private_key>' | xray x25519
# 比較輸出中的 Password (PublicKey) 與配置中的 publicKey
```

**修復**：
```bash
# 用 xray 生成正確 public key
correct_pubkey=$(echo '<private_key>' | xray x25519 | grep 'Password' | awk '{print $NF}')

# 更新配置
python3 -c "
import json
with open('xr.json', 'r') as f:
    c = json.load(f)
for i in c['inbounds']:
    if i.get('tag') == 'reality-vision':
        i['settings']['reality']['publicKey'] = '<correct_pubkey>'
with open('xr.json', 'w') as f:
    json.dump(c, f, indent=2)
"

# 重啟 Xray
pkill -9 xray && xray -c xr.json &
```

### 2. 端口 443 需要 root 權限

**常見錯誤**：maxwell 用戶嘗試綁定 443 端口，失敗（`Permission denied`）。

**解決方案**：
- 使用 root SSH 登入（需要啟用 `PermitRootLogin yes`）
- 或者用 iptables REDIRECT 將 443 轉發到 36621（需要 sudo）
- 或者使用非標準端口（但可能被 ISP 限速）

### 3. ISP 端口限速

**現象**：DDNS 直連速度慢，CF Tunnel 快。

**原因**：ISP 對非常用端口（36621、3399）進行 QoS 限速，443 是標準 HTTPS 端口，不限速。

**解決方案**：將 Reality 端口改為 443，ISP 無法區分代理與正常 HTTPS 流量。

### 4. cloudflared 進程必須運行

**常見錯誤**：Tunnel 配置正確，但 cloudflared 進程沒有運行，WS 節點連不上。

**檢查**：
```bash
pgrep -a cloudflared
ss -tlnp | grep 3399  # WS 端口應監聽
```

**啟動**：
```bash
cd /home/maxwell/.cloudflared
/home/maxwell/agsbx/cloudflared tunnel run f058a2b6-dc66-42d3-a705-379dc3484e17
```