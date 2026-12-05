# homebrew-glide

Glide 的 Homebrew tap。

```bash
brew tap Axingat/glide
brew trust axingat/glide        # Homebrew 7 起第三方 tap 需显式信任
brew install --cask glide
xattr -dr com.apple.quarantine /Applications/Glide.app   # 未公证，必做一次
```

Homebrew 7 已移除 `--no-quarantine`；未公证的 App 装完要清一次 quarantine，或在「系统设置 › 隐私与安全性」点「仍要打开」。
