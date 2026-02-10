// 1. ขออนุญาตแจ้งเตือน
function requestNotificationPermission() {
    Notification.requestPermission().then(permission => {
        if (permission === "granted") {
            console.log("Allowed notifications");
        }
    });
}

// 2. ฟังก์ชันส่งการแจ้งเตือน (เรียกใช้ก่อนถึงคาบ 5 นาที)
function sendAlert(subject) {
    if (Notification.permission === "granted") {
        new Notification("แจ้งเตือนคาบเรียน", {
            body: `อีก 5 นาทีจะเริ่มวิชา: ${subject}`,
            icon: "https://cdn-icons-png.flaticon.com/512/2997/2997300.png"
        });
        // แถม: สั่งให้ iPad สั่นหรือส่งเสียง
        window.navigator.vibrate([200, 100, 200]);
    }
}
