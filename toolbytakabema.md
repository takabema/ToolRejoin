# ToolRejoin
cat << 'EOF' > ~/toolrejoin.sh
#!/bin/bash
trap 'pkill -P $$; echo -e "\n\e[1;31m🛑 Off Tools!\e[0m"; exit' SIGINT SIGTERM EXIT

# ================= MÀN HÌNH GIAO DIỆN NHẬP ID PLACE =================
while true; do
    clear
    echo -e "\e[1;36m========================================\e[0m"
    echo -e "\e[1;32m      ⚙️  TOOL REJOIN TAKABEMA       \e[0m"
    echo -e "\e[1;36m========================================\e[0m"
    echo ""
    echo -ne "\e[1;33m Nhập ID Place: \e[0m"; read -r PLACE_ID

    if [ -z "$PLACE_ID" ] || [[ ! "$PLACE_ID" =~ ^[0-9]+$ ]] || [ ${#PLACE_ID} -lt 7 ]; then
        echo -e "\e[1;31m❌ LỖI: ID không hợp lệ! Vui lòng nhập lại.\e[0m"
        sleep 2
        continue
    fi
    break
done

# ============ HỆ THỐNG QUÉT 4 PHẦN: DELTA - DEL - ZAM - ROBLOX ============
clear
echo -e "\e[1;36m==================================================\e[0m"
echo -e "\e[1;35m🔍 Hệ thống đang tìm kiếm ứng dụng theo 4 bộ lọc...\e[0m"
echo -e "\e[1;36m--------------------------------------------------\e[0m"

# Sửa lỗi quét: Gom danh sách sạch sẽ, loại bỏ dòng trống và lọc trùng bằng sort -u
ALL_CLONES=($(su -c "pm list packages" 2>/dev/null | grep -E "delta|delt|del|zam|roblox" | cut -d: -f2 | tr -d '\r ' | sort -u))
TOTAL_FOUND=${#ALL_CLONES[@]}

if [ $TOTAL_FOUND -eq 0 ]; then
    echo -e "\e[1;31m❌ LỖI: Không tìm thấy clone roblox!\e[0m"
    exit 1
fi

# In danh sách tổng hợp lên màn hình và đánh số thứ tự cho từng file
for i in "${!ALL_CLONES[@]}"; do
    INDEX=$((i + 1))
    echo -e " \e[1;32m[$INDEX]\e[0m Package: \e[1;37m${ALL_CLONES[$i]}\e[0m"
done

echo -e "\e[1;36m--------------------------------------------------\e[0m"
echo -e "\e[1;33m👉 Tìm thấy! $TOTAL_FOUND ứng dụng khả dụng.\e[0m"

# ==================== PHẦN CHỌN VÀ GỘP FILE THÀNH 1 PACK ====================
while true; do
    # stty sane giúp khôi phục cài đặt bàn phím ảo Termux nếu bị đơ
    stty sane
    echo -ne "\e[1;33m Nhập số thứ tự các file muốn gộp thành 1 Pack (Ví dụ: 1 2 3): \e[0m"
    read -r CHOSEN_NUMBERS

    if [ -z "$CHOSEN_NUMBERS" ]; then
        echo -e "\e[1;31m❌ LỖI: Bạn không được để trống! Vui lòng chọn ít nhất 1 Clone.\e[0m"
        continue
    fi

    PACK_POOL=""
    VALID_SELECTION=true
    COUNT_SELECTED=0

    for NUM in $CHOSEN_NUMBERS; do
        if [[ "$NUM" =~ ^[0-9]+$ ]] && [ "$NUM" -ge 1 ] && [ "$NUM" -le "$TOTAL_FOUND" ]; then
            ARRAY_INDEX=$((NUM - 1))
            PACK_POOL="$PACK_POOL ${ALL_CLONES[$ARRAY_INDEX]}"
            COUNT_SELECTED=$((COUNT_SELECTED + 1))
        else
            echo -e "\e[1;31m❌ LỖI: Số [$NUM] không nằm trong danh sách! Vui lòng nhập lại.\e[0m"
            VALID_SELECTION=false
            break
        fi
    done

    if [ "$VALID_SELECTION" = true ]; then
        break
    fi
done

# ==================== KÍCH HOẠT TRÌNH GIÁM SÁT TRÊN PACK ĐÃ CHỌN ====================
clear
echo -e "\e[1;36m==================================================\e[0m"
echo -e "\e[1;32m📦 [HỆ THỐNG] Đã gộp thành công $COUNT_SELECTED file vào thành 1 Pack!\e[0m"
echo -e "\e[1;32m✅ XÁC THỰC HOÀN TẤT \e[0m| \e[1;33mID Game:\e[0m \e[1;32m$PLACE_ID\e[0m"
echo -e "\e[1;35m🚀 TOOL REJOIN ĐANG CHẠY PACKAGE\e[0m"
echo -e "\e[1;36m==================================================\e[0m"
sleep 2

COUNTER=0

while true; do
    for P in $PACK_POOL; do
        echo -e "\e[1;34m⚡ [$(date +%T)] 🔍 Đang quét ngầm:\e[0m \e[1;37m$P\e[0m"
        
        WINDOW_INFO=$(su -c "dumpsys window displays" 2>/dev/null | grep -A 12 "Window.*$P")
        CURRENT_WINDOWS=$(echo "$WINDOW_INFO" | grep -E "mCurrentFocus|mFocusedApp|Window")
        
        if [[ "$CURRENT_WINDOWS" != *"$P"* ]] || ! su -c "pidof $P" >/dev/null; then
            echo -e "\e[1;31m┌────────────────────────────────────────────────┐\e[0m"
            echo -e "\e[1;31m│ ⚠️  CẢNH BÁO: $P bị sập hoặc văng RAM!       │\e[0m"
            echo -e "\e[1;31m│ 🔄 Đang kích hoạt lệnh ép nảy lại cửa sổ...   │\e[0m"
            echo -e "\e[1;31m└────────────────────────────────────────────────┘\e[0m"
            
            su -c "am force-stop $P" >/dev/null 2>&1
            sleep 1
            
            su -c "su 1000 -c sh -c 'am start -n $P/com.roblox.client.MainActivity --windowingMode 5 --user 0 -f 0x10000000'" >/dev/null 2>&1
            sleep 2
            su -c "am start -p $P -a android.intent.action.VIEW -d 'roblox://placeID=$PLACE_ID' --windowingMode 5" >/dev/null 2>&1
            
            echo -e "\e[1;32m✅ Đã Mở lại $P. Đóng hệ thống 30 giây...\e[0m"
            echo -e "\e[1;36m--------------------------------------------------\e[0m"
            sleep 30
        else
            # ⚡ CHỐNG DISCONNECT THEO KÍCH THƯỚC BẤT KỲ (Chu kỳ 45 giây)
            if [ $COUNTER -ge 45 ]; then
                BOUNDS=$(echo "$WINDOW_INFO" | grep -oE "rect=\[[0-9]+,[0-9]+\]\[[0-9]+,[0-9]+\]" | head -n 1 | tr -d 'rect=[]')
                
                if [ ! -z "$BOUNDS" ]; then
                    X1=$(echo $BOUNDS | cut -d, -f1)
                    Y1=$(echo $BOUNDS | cut -d, -f2 | cut -d] -f1)
                    X2=$(echo $BOUNDS | cut -d[ -f2 | cut -d, -f1)
                    Y2=$(echo $BOUNDS | cut -d, -f3)
                    
                    CLICK_X=$(( X1 + (X2 - X1) * 85 / 100 ))
                    CLICK_Y=$(( Y1 + (Y2 - Y1) * 65 / 100 ))
                    
                    su -c "input tap $CLICK_X $CLICK_Y" >/dev/null 2>&1
                fi
            fi
        fi
    done
    
    # ⚡ BOOST XẢ RAM ĐỆM MÁY ẢO CLOUDPHONE CỨ 45 GIÂY/LẦN
    if [ $COUNTER -ge 45 ]; then
        echo -e "\e[1;35m✨ [$(date +%T)] 🛠️  Đang cứu hộ Disconnect & Giải phóng RAM Pack...\e[0m"
        su -c "sync && echo 3 > /proc/sys/vm/drop_caches" >/dev/null 2>&1
        COUNTER=0
    fi

    COUNTER=$((COUNTER + 5))
    echo -e "\e[1;36m--------------------------------------------------\e[0m"
    sleep 5
done
EOF
chmod +x ~/toolrejoin.sh && ~/toolrejoin.sh
