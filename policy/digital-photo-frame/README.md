# Digital Photo Frame public pages

- App homepage (English and Korean): https://psh4607.github.io/policy/digital-photo-frame/home.html
- English: https://psh4607.github.io/policy/digital-photo-frame/
- Korean: https://psh4607.github.io/policy/digital-photo-frame/ko.html
- Policy revision and effective date: December 24, 2026. Support emails and attachments are deleted within 90 days after the inquiry is closed.
- The policy distinguishes the single-list app from the named-album app by the presence of an album management screen, not by a broad version-number range. Cancellation is available while copying photos and disabled while the album save is finalized. Publishing a policy revision does not establish that an app update has shipped.

The Markdown files are the editable source; index.html and ko.html are static rendered copies. Regenerate both HTML files when updating the corresponding Markdown. No client-side JavaScript, analytics, or external fonts are used. These files are independent of the existing policy/gcp pages.

## 2026-10-09 사진 선택기 전용 화면 안내 보완

최신 개발 화면은 ‘사진 추가’에서 시스템 선택기를 바로 열며 새 사진 추가를 위해 전체 사진 읽기 권한을 요청하지 않습니다. 이전 기기 앨범 기능과 기존 원본 URI 재생을 위한 권한 선언을 구분했습니다. 사진 복사·삭제·문의 보관 기준은 유지합니다. 앱 변경의 배포와 정책 웹페이지 배포는 별개입니다.

## 2026-10-10 retained playback preference disclosure

Both policies now disclose the persisted Fit/Fill/Stretch photo display preference and distinguish the retained legacy hint value from the current three-second guidance. Photo handling and the 90-day support retention rule are unchanged.

## 2026-10-11 device gallery and direct Google Photos import

The policies describe device photo permissions and optional Google Photos Picker authorization, selected photo downloads into private offline storage, local media identifiers for duplicate detection, memory-only operation tokens/session data, best-effort session deletion, and removal of Google access separately from deletion of imported photos. Google data use is limited to requested imports, app album management, and frame playback. Auto-sync and Ambient integration are not offered. The 90-day support retention rule is unchanged. Policy publication does not establish an app release, Google authorization verification, or partner approval.

## 2026-10-12 terms of service

- English: https://psh4607.github.io/policy/digital-photo-frame/terms.html
- Korean: https://psh4607.github.io/policy/digital-photo-frame/terms-ko.html
- Terms revision and effective date: October 12, 2026.
- Editable sources: `terms-of-service.en.md` and `terms-of-service.ko.md`; static rendered copies: `terms.html` and `terms-ko.html`. Keep both languages aligned when revising them.
- The homepage links to both terms pages; each terms page links to the homepage, the other language, and the matching privacy policy. Privacy-policy content and the 90-day support retention rule are unchanged.
- Publication does not establish Google OAuth verification approval, an app release, or implementation of an in-app terms consent flow.

## 2026-10-13 same-device gallery album linking

Both languages describe the linked folder feature as build-dependent and under development: original URI references without copies, locally retained album identifiers and state, full photo read permission, permission restoration and paused playback, one-way additions/deletions, and unlinking without modifying originals. Manual imports and the 90-day support retention rule are unchanged. Google Photos Ambient partner approval is pending; policy publication does not establish a feature release.

## 2026-10-13 unlinking into a manual album

Unlinking a device album copies every photo in the current app album into private internal storage before converting that same album to a manual album. Subsequent changes in the source album are no longer reflected. Failure or cancellation preserves the original link and list and cleans temporary copies; deleting a linked album remains a separate action. Gallery originals and the 90-day support retention rule are unchanged. Policy publication does not establish an app release.

## 2026-10-13 system favorites linking

On Android 11 or later, the app can link the device's system MediaStore favorites collection, including when it is empty, and reflect later favorite selections and removals. Gallery-private or cloud-only favorites not shared with MediaStore, people categories, and albums on other devices are excluded. Android 10 or earlier remains folder-only. No additional permission, network transfer, or original-photo modification is introduced. The existing unlink-to-manual behavior and 90-day support retention rule are unchanged. Publishing this policy does not establish an app release.

## 2026-10-14 app language preference

Both languages disclose the build-dependent language setting (follow device language, Korean, English, or Japanese), on-device storage through AndroidX AppCompat on Android 12L or earlier, and Android per-app language settings on Android 13 or later. No new access permission or developer-server transfer is introduced. The 90-day support retention rule is unchanged. Policy publication does not establish an app release.

## 2026-10-15 manual photo and video albums

Builds with media tabs import user-selected videos through the Android system picker or ready Google Photos videos into private local storage. Policies disclose media type and duration, local thumbnails, full-length playback with device audio, sequential photos-then-videos and mixed shuffle. Existing gallery selection and linked albums stay photo-only, no broad video permission is added, and existing retention/deletion and 90-day support commitments remain. Hosting disclosure now names both GitHub Pages and the Cloudflare Pages mirror at https://photo-frame.seongho.dev/ (Korean: /ko). Policy publication does not establish an app release or Google authorization approval.

## 2026-10-15 Google download-format clarification

The policies distinguish device originals, Google image downloads (`=d`, Exif except location), and high-quality transcoded Google video downloads (`=dv`). Original video files or metadata are not guaranteed. This follows Google's Picker media-items guide: https://developers.google.com/photos/picker/guides/media-items . No app data handling or retention commitment changed.

## 2026-10-15 digital clock and on-device face location detection

Builds with the digital clock detect face locations locally to place clocks inside manual-album photos. Face boxes are transient and are not saved; image dimensions, photo-relative automatic/manual placements and size, enablement, preparation and error state remain in private app storage. No identification embeddings, people matching, new photo permissions or external uploads are introduced. Off/cancel can retain completed placements for reuse; photo/album removal cleans related clock records. The bundled model operates on-device. Existing media, hosting, and 90-day support retention disclosures are unchanged. Publishing this policy does not establish an app feature release.

## 2026-10-15 OneDrive and Dropbox (under development)

Both policies disclose personal OneDrive and Dropbox read-only authorization, protected on-device tokens, explicit manual imports, selected direct-child photo folder synchronization while the app is active, offline internal copies and identifiers, complete-success-only membership replacement and deletion cleanup, unlink preserving copies, local account disconnection separately from provider-side revocation, and direct provider HTTPS requests without a developer-operated backend. Existing clock disclosures and the 90-day support retention rule are preserved. Publication does not establish app release, provider production approval, or runtime verification.

## 2026-10-15 기기 동영상 선택 개정

개발 중인 사진·동영상별 갤러리/외부 가져오기, 자체 선택 화면의 최근·앨범 탐색과 미디어 종류 분리, Android 13 이상 동영상 읽기 권한 및 Android 14 이상 제한된 사진·동영상 접근을 양 언어 Markdown과 HTML에 반영했습니다. 기기 앨범 자동 연결은 사진만 지원하며, Google 선택 화면의 혼합 표시와 앱의 다운로드 전 종류 필터, OneDrive·Dropbox 수동 동영상 가져오기도 설명하며 폴더 자동 연결은 사진만 지원합니다. 문의 종료 후 90일 이내 삭제 약속은 유지합니다. 정책 게시는 앱 출시를 의미하지 않습니다.

## 2026-10-15 MediaPipe statistics disclosure

Both policies disclose MediaPipe Tasks Android 0.10.35 task usage, performance, initialization errors and transport device/system/network context sent to Google for measuring, debugging and improving the SDK. Photos, videos and face locations stay on device. The app has no independent statistics opt-out while using the detector; local data deletion does not delete Google-held statistics. No unverified identifier or retention claim is made. Support correspondence retention remains 90 days after closure.

## 2026-10-15 in-app updates and remote policy

Both policies describe Google Play In-App Updates 2.1.0 metadata handling, the public HTTPS update-policy JSON without URL parameters or app-generated identifiers, locally persisted policy/revision/confirmed mandatory target/deferrals, optional Settings-only prompts, and confirmed mandatory-update restrictions. Existing MediaPipe statistics and other disclosures are preserved. Publishing the policy does not establish an app release or Play Console Data safety approval. The initial `update-policy.json` revision 1 enables the policy with minimum version 0 and no release overrides; it blocks no installed version and leaves optional updates Flexible by default.

## 2026-12-23 Google Photos Ambient development builds

Both policies cover optional account and frame registration, encrypted local credentials, temporary online playback and disconnection. This update does not announce a public release.

## 2026-12-23 Closed testing

The Ambient connection screen reads `ambient-beta.json` anonymously. Update `used` and `checkedAt` together from the Google Auth Platform Audience counter for this project. The count is cumulative across unverified scopes. Never subtract disconnects or include account data. Keep this file separate from the app update policy.

## 2026-12-23 Linked Google Photos albums

The Korean and English policies describe selected album names and IDs, cover and thumbnail requests, full-screen previews and online playback in development and closed testing builds.

## 2026-12-24 Google Photos Ambient

The policy describes the optional encrypted photo cache for development and closed testing builds that include its switch. Existing connections remain memory-only until enabled. This update does not publish an app build.

The album management section describes encrypted aliases, hashed references for covers and playback, selection changes and explicit Picker copies.
