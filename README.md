<div align="center">
<h1>🎮 BigLinux Gaming Optimizer (BGO)</h1>
<p>
<img src="https://img.shields.io/badge/Platform-Linux_Distros-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Platform" />
<img src="https://img.shields.io/badge/Core-Bash_Script_%2B_Wine_WOW64-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Core" />
<img src="https://img.shields.io/github/v/release/dinoking-iot/biglinux-gaming-optimizer-bgo-?style=for-the-badge&label=Version&color=blue&display_name=release" alt="Version" />
<img src="https://img.shields.io/badge/Graphics-Vulkan_32%2F64--bit-brightgreen?style=for-the-badge" alt="Graphics" />
<img src="https://img.shields.io/badge/Safety-Rollback_Supported-orange?style=for-the-badge" alt="Safety" />
</p>
</div>


> EN: An all-in-one automation suite that configures GPU drivers, Vulkan, low-latency kernels, Windows runtimes, and Pure Wine WOW64 to turn major Linux distributions into high-performance gaming rigs in one command.

> VI: Bộ công cụ tự động hóa toàn diện giúp cấu hình trình điều khiển đồ họa, Vulkan, nhân hệ điều hành độ trễ thấp, thư viện Windows và Pure Wine WOW64 để biến các bản phân phối Linux thành cỗ máy chơi game mạnh mẽ chỉ với một lệnh.

---

📊 Technical Specs / Thông số kỹ thuật

---

• OS Support / Hệ điều hành: BigLinux, Arch, Manjaro, Debian, Ubuntu, Fedora

• Architecture / Kiến trúc: Hybrid 32/64-bit Multilib & Pure Wine WOW64

• Graphics Stack / Đồ họa & Tay cầm: Auto GPU Drivers, Vulkan ICD 32/64-bit, Gamepad Support

• Kernel Tuning / Nhân hệ điều hành: BigLinux, XanMod, Zen Low-Latency Kernel

• Safety Modes / Chế độ an toàn: `--status` (Audit), `--clean-cache`, `--rollback` (Restore)

---

✨ Key Highlights / Điểm nổi bật

---

• Multi-Distro & Multilib Automation / Đa nền tảng và kiến trúc lai: Automatically unlocks 32/64-bit libraries across Arch, Debian/Ubuntu, and Fedora bases so both classic and modern titles run smoothly. (Tự động mở khóa và cấu hình môi trường 32/64-bit hoàn chỉnh trên nhiều bản phân phối để vận hành mượt mà cả game cũ lẫn mới.)

• Auto GPU, Vulkan & Low-Latency Kernel / Tối ưu đồ họa và nhân hệ thống: Detects your graphics hardware, installs 32/64-bit Vulkan ICD drivers, configures controllers, and sets up gaming kernels like XanMod or Zen. (Tự động nhận diện card đồ họa, cài đặt Vulkan ICD 32/64-bit, hỗ trợ tay cầm và thiết lập nhân hiệu năng cao như XanMod hoặc Zen.)

• Complete Windows Runtimes / Đầy đủ thư viện thiết yếu: Installs DirectX 9–12, .NET, Visual C++, Java, and WebView2 in a single pass to eliminate missing dependency crashes. (Cài đặt trọn bộ DirectX 9–12, .NET, Visual C++, Java và WebView2 chỉ trong một lần chạy để loại bỏ lỗi thiếu thư viện.)

• Deep System & Memory Tuning / Tinh chỉnh hệ thống chuyên sâu: Applies `vm.max_map_count` limits for Star Citizen and anti-cheat engines, enables GameMode, and resolves USB hub, audio, and network dropouts. (Tối ưu bộ nhớ ảo đạt chuẩn cho Star Citizen và hệ thống chống gian lận, bật GameMode và khắc phục lỗi âm thanh, cổng USB, rớt mạng.)

• Pure Wine WOW64 & Instant Rollback / Chạy trực tiếp và hoàn nguyên an toàn: Sets up clean WOW64 for double-click `.exe` execution alongside `--status`, `--clean-cache`, and full `--rollback` recovery. (Thiết lập môi trường Wine WOW64 gọn nhẹ giúp mở tệp `.exe` nhanh chóng, đi kèm công cụ kiểm tra, dọn bộ nhớ đệm và khôi phục mặc định bất cứ lúc nào.)

---

🚀 Installation & Usage / Hướng dẫn cài đặt và sử dụng

---

1. Download Package / Tải gói cài đặt: Grab the latest `BGO` release archive from the Releases sidebar and extract it. (Tải gói phát hành mới nhất ở mục Releases phía cột bên phải và giải nén.)
   
2. Run Full Optimization / Chạy tối ưu hóa toàn diện: Open a terminal in the extracted folder, grant execute permission, and run `chmod +x biglinux_gaming_optimizer.sh && sudo ./biglinux_gaming_optimizer.sh --install`. (Mở dòng lệnh tại thư mục vừa giải nén, cấp quyền thực thi và chạy lệnh cài đặt tự động.)

3. Manage & Reboot / Quản lý và khởi động lại: Reboot your PC to apply kernel changes; use `--status` to audit, `--clean-cache` to free space, or `--rollback` to revert all tweaks. (Khởi động lại máy tính để áp dụng nhân hệ điều hành mới; dùng `--status` để kiểm tra, `--clean-cache` để dọn rác hoặc `--rollback` để khôi phục mặc định.)

---

<div align="center">
<a href="https://github.com/dinoking-iot/BIGLINUX-GAMING-OPTIMIZER-BGO-/releases/latest">
<img src="https://img.shields.io/badge/DOWNLOAD_LATEST_RELEASE-GitHub_Releases-2ea44f?style=for-the-badge&logo=github&logoColor=white" alt="Download Latest Release" />
</a>
</div>

---

🤝 Community & Feedback / Cộng đồng & Phản hồi

• Developer / Tác giả: dinoking

• Issue Reports / Báo cáo sự cố: Open an issue in this repository with your `--status` output if you need help troubleshooting on your distribution. (Mở mục Issues tại kho lưu trữ này kèm kết quả lệnh `--status` nếu bạn cần hỗ trợ xử lý sự cố trên bản phân phối của mình.)

---

If you find this project helpful, please click Star at the top to support future updates! / Nếu thấy dự án hữu ích, hãy nhấn Star ở góc trên để ủng hộ các bản cập nhật tiếp theo!
