```
gpg --full-generate-key    # 创建 GPG 密钥
gpg --list-secret-keys     # 查看密钥
gpg --armor --export xhaa123@outlook.com > pubkey.asc  # 导出公钥

gpg --export-secret-keys --armor 1045B302F387B97D916D63F425B733CC69E51A25 > secret.asc # 宿主机导出私钥：

# 1. 导出 flarebird.gpg
gpg --export --armor 1045B302F387B97D916D63F425B733CC69E51A25 > flarebird.gpg

# 2. 生成 trusted 文件（仅主 key）
gpg --with-colons --fingerprint | awk -F: '/^pub:/ {getline; print $10":4:"}' > flarebird-trusted

# 3. 创建空的 revoked
touch flarebird-revoked

for f in *-x86_64.pkg.tar.zst; do
  gpg --local-user 1045B302F387B97D916D63F425B733CC69E51A25 --detach-sign -o "$f.sig" "$f"
done

repo-add -s extra.db.tar.zst *-x86_64.pkg.tar.zst


sudo pacman-key --add secret.asc
sudo pacman-key --lsign-key 882DCFE48E2051D48E2562ABF3B607488DB35A47
```
