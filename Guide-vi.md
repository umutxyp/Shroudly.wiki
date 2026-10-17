# Shroudly: hướng dẫn sử dụng

**Shroudly** là ứng dụng máy tính miễn phí, mã nguồn mở dành cho Windows, macOS và Linux, giúp mở các trang web và ứng dụng bị chặn do kiểm duyệt internet. Đây không phải là VPN: không có máy chủ trung gian, không cần tài khoản và không phải cấu hình gì. Khi bạn đóng ứng dụng, máy tính của bạn vẫn y nguyên như trước.

## Shroudly làm gì

Hầu hết các bộ lọc internet quyết định chặn cái gì bằng cách đọc gói tin đầu tiên của mỗi kết nối. Gói tin đó chứa tên trang bạn đang mở (TLS "SNI" hoặc HTTP "Host"). Shroudly chạy một proxy nhỏ ngay trên máy tính của bạn và gửi gói tin đầu tiên đó ở dạng mà bộ lọc không đọc được, trong khi trang thật vẫn nhận được nó nguyên vẹn. Nhiều bộ lọc còn trả lời các truy vấn tên miền (DNS) bằng địa chỉ giả; Shroudly tra cứu tên miền qua DNS mã hóa, nên những câu trả lời giả đó không còn đến được với bạn.

- **Lưu lượng của bạn vẫn đi thẳng đến trang thật.** Không có gì đi qua máy chủ của bất kỳ ai khác, nên tốc độ vẫn như cũ.
- **Tự tìm ra cách hiệu quả.** Với mỗi trang bị chặn, Shroudly lần lượt thử từng kỹ thuật của mình, dùng kỹ thuật hiệu quả và ghi nhớ nó.
- **Tự khắc phục những gì có thể.** Khi Shroudly thấy điều gì đang cản trở (Discord hoặc Roblox bị chặn trên mạng của bạn, một chương trình bị kẹt vì được mở mà không đi qua Shroudly, một trang cần Chế độ nâng cao), nó sẽ bật những gì cần thiết và báo cho bạn bằng một dòng. Bạn không cần tìm gì trong phần cài đặt.
- **Các kết nối không bị chặn được cho đi qua nguyên vẹn.**
- **Không thay đổi gì vĩnh viễn.** Khi bảo vệ đang bật, Shroudly trỏ proxy hệ thống về chính nó; khi bạn tắt bảo vệ, thoát ứng dụng, đăng xuất, hoặc thậm chí khi ứng dụng bị sập, cài đặt trước đó đều được khôi phục.

## Những điều Shroudly không làm được

- **Không ẩn địa chỉ IP của bạn.** Shroudly không phải là VPN. Một dịch vụ tự từ chối người dùng từ quốc gia của bạn (do quy định riêng của họ hoặc do lệnh trừng phạt) vẫn sẽ từ chối bạn. Shroudly sẽ cho bạn biết khi chính trang đó từ chối bạn, để bạn không phải thử mãi.
- **Không thể truy cập địa chỉ đã bị chặn hẳn.** Nếu mạng chặn chính địa chỉ IP của trang chứ không phải tên của nó, chỉ VPN hoặc một đường hầm tương tự mới vượt qua được.

## Tải về và cài đặt

Các liên kết sau luôn tải về phiên bản mới nhất:

| Hệ điều hành | Intel / AMD (x64) | ARM |
|----|----|----|
| **Windows 10 trở lên** | [Trình cài đặt (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Trình cài đặt (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **macOS 12 trở lên** | [Intel Mac (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Mọi bản Linux** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |

- **Windows:** chạy trình cài đặt. Nếu Windows cảnh báo ứng dụng đến từ nhà phát hành không xác định, hãy chọn **Thông tin thêm → Vẫn chạy** (More info → Run anyway).
- **macOS:** mở tệp `.dmg` và kéo Shroudly vào thư mục Ứng dụng. Nếu macOS không cho mở, hãy thử mở một lần, sau đó vào **Cài đặt hệ thống → Quyền riêng tư & Bảo mật** (System Settings → Privacy & Security) và chọn **Vẫn mở** (Open Anyway).
- **Debian / Ubuntu:** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch:** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL:** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm`
- **openSUSE:** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage:** `chmod +x Shroudly-*.AppImage`, sau đó chạy tệp.

Linux cần glibc 2.28 trở lên (Debian 10, Ubuntu 18.04, Fedora 29 hoặc mới hơn). Không cần quyền quản trị, trừ khi dùng Chế độ nâng cao.

**Bản cập nhật tự cài đặt.** Shroudly kiểm tra phiên bản mới khi khởi động và cứ mỗi nửa giờ một lần, tải về ở chế độ nền và cài đặt vào lần khởi động lại tiếp theo. Nếu đang có trò chơi hoặc cuộc gọi Discord chạy qua Shroudly, ứng dụng sẽ đợi đến khi trò chơi được đóng hoặc cuộc gọi kết thúc.

## Lần đầu sử dụng

1. Mở Shroudly và nhấn **Bật bảo vệ**.
2. Mở trang từng bị chặn. Lần đầu tiên, Shroudly có thể cần một chút thời gian để tìm ra kỹ thuật mà mạng của bạn cần; sau đó, trang sẽ mở ngay lập tức.
3. Nếu Shroudly hiện một dòng ngắn về việc nó đã bật hoặc khởi động lại thứ gì đó, thì đó chính là cách khắc phục: bạn không cần làm gì thêm.
4. Để dừng, nhấn **Tắt bảo vệ**. Mọi thứ sẽ trở lại như cũ.

Shroudly vẫn tiếp tục chạy nền khi bạn đóng cửa sổ, với một biểu tượng ở vùng thông báo (thanh menu trên macOS). Ứng dụng ghi nhớ việc bạn có để bảo vệ bật hay không, nên sau khi khởi động lại nó sẽ trở lại đúng trạng thái đó. **Mở khi đăng nhập** sẽ khởi động Shroudly cùng với máy tính của bạn.

## Cài đặt

- **Ngôn ngữ:** ứng dụng hiển thị theo ngôn ngữ của hệ thống; bạn có thể đổi ngôn ngữ tại đây.
- **Chế độ tự động:** tự tìm kỹ thuật hiệu quả cho từng trang bị chặn. Hãy để bật. **Chiến lược vượt chặn** là kỹ thuật được thử đầu tiên; bạn hiếm khi cần thay đổi nó.
- **Chống đầu độc DNS:** tra cứu tên miền qua DNS mã hóa, để các câu trả lời giả từ mạng của bạn không đến được với bạn. Hãy để bật.
- **Định tuyến:** **Tất cả các trang (khuyên dùng)** cho mọi trang đi qua Shroudly, nên một trang bị chặn vẫn mở được mà bạn không cần khai báo trước; các trang không bị chặn được cho đi qua nguyên vẹn. **Chỉ các trang trong danh sách** chỉ cho các trang có trong danh sách đi qua Shroudly; danh sách được tự động cập nhật, và bạn cũng có thể tự viết danh sách của mình.
- **Ứng dụng Discord** (Windows, macOS): ứng dụng Discord kiểm tra bản cập nhật trước khi mở, và bước kiểm tra này bỏ qua proxy hệ thống, nên trên mạng bị lọc, Discord có thể bị kẹt ở bước kiểm tra cập nhật ("Checking for updates"). Cài đặt này đưa Discord đi qua Shroudly bằng cách thêm một dòng vào tệp cấu hình của Discord; tắt cài đặt này sẽ xóa dòng đó. Shroudly tự bật cài đặt này khi Discord bị chặn trên mạng của bạn, và khởi động lại Discord nếu nó đang bị kẹt; Discord đang hoạt động bình thường thì được giữ nguyên.
- **Trò chơi và ứng dụng (Roblox)** (Windows, macOS): một số chương trình bỏ qua proxy hệ thống nhưng tuân theo thiết lập `HTTPS_PROXY`, trong đó có Roblox, Roblox Studio và trình cài đặt của chúng. Cài đặt này đưa các chương trình đó đi qua Shroudly. Shroudly tự bật cài đặt này khi Roblox bị chặn trên mạng của bạn, và khởi động lại ứng dụng Roblox hoặc trình cài đặt qua chính nó nếu chúng đã được mở mà không đi qua Shroudly. Shroudly không bao giờ đóng Roblox Studio, vì trong đó có thể có công việc chưa lưu: nếu Shroudly yêu cầu, hãy lưu công việc của bạn, đóng Studio rồi mở lại.
- **Chế độ nâng cao** (Windows x64, Linux): dành cho các mạng theo dõi toàn bộ kết nối chứ không chỉ cách kết nối bắt đầu. Chế độ này tác động trực tiếp lên các gói tin, nên cũng áp dụng được cho các chương trình bỏ qua mọi thiết lập proxy. Shroudly tự bật chế độ này khi một trang cần đến nó và cho bạn biết lý do trước; hãy cho phép khi máy tính yêu cầu quyền quản trị. Chế độ này hoàn tác mọi thay đổi khi được tắt hoặc khi bạn thoát ứng dụng.
- Một công tắc bạn tự tay tắt sẽ giữ nguyên trạng thái tắt trong hai tuần; sau đó, Shroudly có thể bật lại nếu cùng vấn đề đó quay lại.
- **Kiểm tra trang:** nhập địa chỉ của một trang; Shroudly sẽ thử mọi kỹ thuật trên trang đó và cho bạn biết cái gì đang chặn nó, kỹ thuật nào hiệu quả, hoặc chính trang đó đang từ chối bạn.
- **Tự động cài đặt bản cập nhật**, **Hiện thông báo**, **Tính tôi vào tổng số trực tuyến** (đếm ẩn danh số bản Shroudly đang chạy; xem phần Quyền riêng tư), **Thu nhỏ xuống khay** và **Hiện biểu tượng ở vùng thông báo**: khi biểu tượng bị ẩn, hãy mở Shroudly thêm một lần nữa để hiện cửa sổ của nó.
- **Thoát Shroudly:** tắt bảo vệ và khôi phục mọi cài đặt như cũ.

## Khi có thứ không mở được

Hãy làm lần lượt theo thứ tự; hầu hết các vấn đề sẽ được giải quyết ở một trong các bước này.

1. **Cập nhật.** So sánh phiên bản trên trang **Giới thiệu** với bản phát hành mới nhất.
2. **Mỗi lúc chỉ dùng một công cụ.** Các công cụ vượt chặn và VPN khác (GoodbyeDPI, zapret, SplitWire, WARP, ứng dụng VPN) thay đổi chính những kết nối mà Shroudly xử lý, hoặc proxy hệ thống. Shroudly sẽ ghi vào **Nhật ký** khi phát hiện một công cụ như vậy. Hãy đóng các công cụ kia, rồi nhấn **Bật bảo vệ** lại.
3. **Hãy để bảo vệ luôn bật.** Mỗi lần tắt rồi bật lại đều làm gián đoạn các ứng dụng đang kết nối.
4. **Hãy để Shroudly làm xong.** Shroudly tự bật những gì cần thiết, kể cả cho Discord, Roblox và Roblox Studio, rồi báo cho bạn bằng một dòng. Nếu máy tính hỏi quyền cho **Chế độ nâng cao**, hãy cho phép. Nếu Shroudly yêu cầu bạn mở lại Roblox Studio, hãy lưu công việc trước.
5. **Một chương trình bỏ qua mọi thiết lập proxy:** bật **Chế độ nâng cao** (Windows x64, Linux). Nếu các tên miền mà chương trình dùng cũng bị chặn ở DNS, hãy đặt DNS của hệ thống sang một DNS mã hóa, ví dụ `1.1.1.1` với DNS over HTTPS được bật.
6. **Vẫn không được:** dùng **Kiểm tra trang**. Kết quả sẽ cho biết vấn đề là gì.

## Ý nghĩa của các thông báo

| Thông báo | Ý nghĩa |
|----|----|
| *bị chặn ở đây, đã mở bằng …* | Trang này bị chặn trên mạng của bạn và Shroudly đã tìm ra kỹ thuật để mở nó. Bạn không cần làm gì. |
| *Discord bị chặn trên mạng này …* / *Roblox bị chặn trên mạng này …* | Shroudly đã tự bật những gì ứng dụng đó cần. Bạn không cần làm gì. |
| *Roblox không kết nối được …* | Shroudly đã khởi động lại Roblox qua chính nó. Hãy vào lại trò chơi của bạn. |
| *Roblox Studio đã mở trước khi Shroudly kịp tiếp quản kết nối của nó …* | Hãy lưu công việc của bạn, đóng Roblox Studio rồi mở lại. |
| *… cần Chế độ nâng cao trên mạng này …* | Hãy cho phép khi máy tính hỏi quyền. |
| *Không thể mở … bằng bất kỳ cách nào* | Mọi kỹ thuật đều bị từ chối. **Chế độ nâng cao** thường có ích trên những mạng lọc sâu đến mức này. |
| *kết nối được, rồi bị mạng cắt* | Mạng để kết nối bắt đầu rồi chặn nó lại. **Chế độ nâng cao** có thể giúp ích. Nếu chính địa chỉ của trang bị chặn, chỉ VPN mới vượt qua được. |
| *không phản hồi, trong khi phần còn lại của trang vẫn chạy qua Shroudly* | Một địa chỉ của một trang vốn vẫn hoạt động bình thường (một API, một trình theo dõi) không phản hồi. Đây không phải do bị chặn; bạn không cần làm gì. |
| *chính máy chủ đã từ chối kết nối* | Chính trang web, chứ không phải mạng, đã từ chối kết nối. Đây không phải do bị chặn. |
| *Cũng đang chạy: …* | Một công cụ vượt chặn khác hoặc VPN đang chạy cùng lúc. Hãy đóng một trong hai. |
| *Một chương trình khác đã thay đổi proxy hệ thống* | Một VPN hoặc công cụ khác đã chiếm quyền proxy hệ thống. Hãy đóng nó, hoặc nhấn nút để đặt Shroudly làm proxy hệ thống trở lại. |
| *DNS mã hóa bị chặn trên mạng này* | Shroudly tự động tiếp tục thử các đường khác; cho đến khi có một đường đi qua được, một số trang có thể chậm. |

## Quyền riêng tư

Shroudly không thu thập dữ liệu cá nhân và không có tài khoản. Những nơi duy nhất ứng dụng kết nối tới là:

- **Bộ đếm trực tuyến**, chỉ khi **Tính tôi vào tổng số trực tuyến** được bật và chỉ trong lúc bảo vệ đang bật: một số ngẫu nhiên thay đổi mỗi lần ứng dụng khởi động. Không lưu địa chỉ hay bất kỳ thông tin nào khác.
- **GitHub**, để cập nhật và lấy danh sách các trang bị chặn.
- **Máy chủ DNS mã hóa** (như Cloudflare, Google và Quad9) để tra cứu tên miền, khi **Chống đầu độc DNS** đang bật.
- **Máy chủ cập nhật của Discord**, chỉ khi bật **Ứng dụng Discord**; Shroudly gửi đúng những yêu cầu mà chính Discord vẫn gửi.
- **Chính trang web đó**, một lần, khi bạn dùng **Kiểm tra trang** hoặc khi một trang liên tục bị cắt kết nối: một yêu cầu thông thường tới trang chủ của nó, để xem có phải chính trang đó từ chối bạn hay không.
- **Discord hoặc Roblox**, chỉ trong lúc bảo vệ đang bật và chỉ khi ứng dụng đó đã được cài đặt, tối đa một lần mỗi sáu giờ: một lần tra cứu tên miền và một kết nối tới máy chủ của họ, giống hệt những gì chính ứng dụng đó thực hiện, để biết mạng của bạn có chặn chúng hay không. Không có thông tin nào về bạn được gửi đi.

Việc kỹ thuật nào đã mở trang bị chặn nào chỉ được ghi nhớ trên máy tính của bạn, trong một thời gian có hạn, và không bao giờ được gửi đi đâu. Mô tả đầy đủ, kèm liên kết tới chính sách quyền riêng tư của từng dịch vụ, có trong [README](https://github.com/umutxyp/Shroudly#privacy).

## Báo cáo sự cố

1. Đảm bảo bạn đang dùng phiên bản mới nhất và không có công cụ vượt chặn hay VPN nào khác đang chạy.
2. Tái hiện sự cố, rồi mở **Nhật ký** và sao chép toàn bộ nội dung từ đầu phiên cho đến sau khi sự cố xảy ra.
3. Mở một issue tại <https://github.com/umutxyp/Shroudly/issues/new>. Ghi rõ trang hoặc chương trình nào bị lỗi, hệ điều hành và nhà cung cấp internet của bạn, rồi dán nhật ký vào. Nhật ký có chứa tên các trang bạn đã mở; hãy xóa những trang bạn không muốn chia sẻ.

**Sự cố bảo mật** (bất cứ điều gì có thể gây hại cho người dùng) không nên được báo cáo công khai. Hãy báo cáo riêng tư tại <https://github.com/umutxyp/Shroudly/security/advisories/new>.

## An toàn và nguồn chính thức

Shroudly chỉ được phát hành trên [trang Releases](https://github.com/umutxyp/Shroudly/releases) của dự án này và tại <https://shroudly.codeshare.me>. Mọi bản phát hành đều được GitHub Actions xây dựng từ mã nguồn công khai, và mọi gói đều được cài đặt và khởi chạy thử trên chính hệ điều hành của nó trước khi phát hành. Đừng bao giờ tải Shroudly từ bất kỳ nơi nào khác. Người của dự án sẽ không bao giờ yêu cầu bạn cung cấp mật khẩu, token, hay chạy một tệp do họ gửi.

## Giới thiệu

Shroudly được tạo ra bởi **[Codeshare](https://codeshare.me)** (Codeshare Technology Ltd), đơn vị xây dựng phần mềm cho các cộng đồng trực tuyến và luôn giữ phần cốt lõi của phần mềm đó miễn phí. Ứng dụng được phát triển bởi **[Umut Bayraktar](https://github.com/umutxyp)**. Mã nguồn được phát hành theo giấy phép MIT.

Bộ máy xử lý của ứng dụng, `shroudly-core`, được viết từ đầu bằng C. Các kỹ thuật của nó dựa trên nghiên cứu công khai đứng sau GoodbyeDPI và zapret, được triển khai lại một cách độc lập, và nó nhận diện các trang chặn của bên kiểm duyệt dựa trên dữ liệu mở của [OONI](https://ooni.org/). Trang dự án nằm tại <https://codeshare.me/projects/shroudly>.

*Shroudly — Vô hình. Không thể ngăn cản.*
