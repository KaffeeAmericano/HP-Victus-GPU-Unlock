# Read-only setup and recovery

## English

1. Use the pinned UEFI source revision linked in the README. The archived build manifest records the following command with Rust and the `x86_64-unknown-uefi` target installed.

   ```powershell
   rustup target add x86_64-unknown-uefi
   cargo build --locked --release -p loader --target x86_64-unknown-uefi --no-default-features
   ```

2. On a backed-up FAT32 USB stick, use `EFI/BOOT/BOOTX64.EFI` for the resulting `target/x86_64-unknown-uefi/release/loader.efi`. Check the destination drive and preserve any existing boot file before replacing it. Use the firmware's one-time boot menu. If firmware rejects the image, stop and boot the original Windows entry.
3. Verify the loader explicitly identifies itself as read-only and detects `10de:2820`. Stop if it shows a GPU-write banner. Preserve the log locally and inspect it for identifiers before sharing any excerpt.
4. To return to normal boot, fully shut down, remove the USB stick and start the original Windows Boot Manager entry. If necessary, select that entry from the firmware boot menu. Check the display and GPU status in Device Manager. Recovery is based on the upstream procedure and has not been exercised during this review.

The archived read-only EFI has SHA-256 `a4f9d3a0e652400ee4d0f09f1f298adc246d8c9c8f4746f82eae4a051acd523d`. This identifies the archived file. A fresh build can differ with the toolchain. A byte-for-byte rebuild has not been verified.

## 한국어

1. README에 링크된 UEFI 원본 커밋을 사용합니다. Rust와 `x86_64-unknown-uefi` 타깃을 설치하고 위의 빌드 명령으로 읽기 전용 로더를 만듭니다. 이 명령은 기존 빌드 매니페스트에서 확인했습니다.
2. 백업된 FAT32 USB에 `target/x86_64-unknown-uefi/release/loader.efi`를 `EFI/BOOT/BOOTX64.EFI`로 배치합니다. 대상 드라이브를 확인하고 기존 부팅 파일은 교체 전 보존합니다. 펌웨어의 일회성 부팅 메뉴에서 USB를 선택합니다. 펌웨어가 실행을 거부하면 중단하고 기존 Windows 항목으로 부팅합니다.
3. 로더 화면의 읽기 전용 표시와 장치 ID `10de:2820`을 확인합니다. GPU 쓰기 안내가 표시되면 중단합니다. 로그는 로컬에 보관하고 공개할 부분에 식별 정보가 있는지 확인합니다.
4. 정상 부팅으로 돌아가려면 완전히 종료한 뒤 USB를 제거하고 기존 Windows Boot Manager 항목으로 시작합니다. 필요한 경우 펌웨어 부팅 메뉴에서 해당 항목을 선택합니다. 화면 출력과 장치 관리자의 GPU 상태를 확인합니다. 복구 단계는 원본 문서를 바탕으로 정리했으며 이번 검토에서는 실제 복구를 실행하지 않았습니다.

위 SHA-256은 보관된 읽기 전용 파일의 식별값입니다. 도구 체인에 따라 새 빌드의 해시는 달라질 수 있습니다. 동일 바이트 재빌드는 확인되지 않았습니다.
