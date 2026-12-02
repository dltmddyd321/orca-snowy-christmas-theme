# Snowy Christmas

A pixel-art Christmas night theme for [Orca](https://github.com/stablyai/orca).
A cute Rudolph and Santa stand on a snowy hill while snow slowly falls behind your chats and terminals.

![Snowy Christmas](images/cover.png)

## Install

Open a terminal tab **inside Orca** and run:

```sh
orca plugin install dltmddyd321/orca-snowy-christmas-theme
```

Orca adds the `orca` command to its own terminals. In macOS Terminal or iTerm it may not be found (`command not found: orca`); use the full path there:

```sh
/Applications/Orca.app/Contents/Resources/bin/orca plugin install dltmddyd321/orca-snowy-christmas-theme
```

Then choose **Snowy Christmas Night** under Settings → Appearance (and as the terminal theme if you like).

## See the picture clearly

The background only shows through translucent terminals and chats.
Set **Background Opacity** to about **0.2** in Settings. With the default value (opaque) you only see the dark blue theme color.

- The falling snow is a 24-second looping AV1 video. It plays while the Orca window is focused and macOS "Reduce motion" is off; otherwise the still image shows.

---

## 한국어 안내

Orca용 도트 그림 크리스마스 테마입니다. 눈 덮인 언덕 위의 루돌프와 산타 뒤로 눈이 천천히 내립니다.

1. **Orca 안의 터미널**에서 위 명령어를 입력해 설치합니다. macOS 기본 터미널이나 iTerm에서는 `orca` 명령어를 못 찾을 수 있으니, 그때는 위의 전체 경로 명령어를 쓰세요.
2. 설정 → 모양에서 **Snowy Christmas Night**를 고릅니다.
3. 설정에서 **배경 불투명도**를 **0.2** 정도로 낮춥니다. 기본값(불투명)이면 그림이 가려져 파란 배경만 보입니다.

눈 내리는 영상은 Orca 창이 활성 상태이고 macOS "동작 줄이기"가 꺼져 있을 때 재생됩니다.

## License

MIT
