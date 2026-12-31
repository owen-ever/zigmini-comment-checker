# zigmini-comment-checker

`comment-checker` is the small program that finds comments in code for
[OMO (oh-my-openagent)](https://github.com/code-yeongyu/oh-my-openagent), which asks an agent to look at the comments it wrote again. The engine of [zigmini](https://github.com/owen-ever/zigmini) is built from OMO with changes. It
downloads this program from the releases here the first time an agent changes a file, and checks its SHA-256.

- **Nothing here is changed.** Every file of the program and the checksum file are the files of upstream's own release, byte for byte.
- **The tag is that of upstream's release** the files come from. zigmini didn't write this program, so don't report problems of a copy from here to its authors.
- There's nothing to install by hand.

## v0.8.0

From <https://github.com/code-yeongyu/go-claude-code-comment-checker/releases/tag/v0.8.0>, built from commit `ec3c30c1f4c51a245ab82ffca74241868f902f3f`.

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `comment-checker_v0.8.0_darwin_amd64.tar.gz` | 5522238 | `7408f026ece59fcc90fb7e598364e3c947e1cab277e59c639bf59096822ee4dc` |
| `comment-checker_v0.8.0_darwin_arm64.tar.gz` | 5786324 | `ac73b76f1ecf9615e859a0a7a00e76f25305563f87a7ee168cdd2e76c8e3855a` |
| `comment-checker_v0.8.0_linux_amd64.tar.gz` | 5616349 | `0ff026fe244aa0af9567d53b0461c97abf5a50f86ce1ceb5531fd5419497dd4f` |
| `comment-checker_v0.8.0_linux_arm64.tar.gz` | 5523338 | `213e6d06c3d93c0614cc81ff52d542ad0fb59bc66af9d93c532981e098f18ae6` |
| `comment-checker_v0.8.0_windows_amd64.zip` | 5389110 | `6f69120be60b64bc25f8e36666b23bc4c2c62769b4da0a19b3b533f6c824ce95` |

## Licenses

- The program is under the MIT License: [`LICENSE`](LICENSE).
- The program contains code of 31 tree-sitter grammars, the Rust standard library and Rust packages of other authors: [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).

## 한국어

`comment-checker`는 OMO가 에이전트에게 새로 쓴 주석을 다시 보게 할 때, 코드에서 주석을 찾는 작은 프로그램입니다. zigmini의 엔진은 에이전트가 파일을 처음 고칠 때 이 프로그램을 여기의 릴리스에서 받고 SHA-256을 확인합니다.

- **바꾼 것이 없습니다.** 프로그램과 체크섬 파일은 공식 릴리스의 파일 그대로입니다. 태그도 공식 릴리스와 같습니다.
- 직접 설치할 것은 없습니다.
- 프로그램의 라이선스는 MIT입니다. 라이선스와 고지는 `LICENSE`와 `THIRD-PARTY-NOTICES.md`에 있습니다.
