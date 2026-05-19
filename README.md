# rating-page
<script>
    // استرجاع قيمة العداد من التخزين أو البدء من صفر
    let count = parseInt(localStorage.getItem("ratingCount") || "0");

    function updateDisplay() {
        document.getElementById("count").textContent = count;
    }

    function startRating() {
        count++;
        localStorage.setItem("ratingCount", count);
        updateDisplay();
        window.location.href = "https://elmiyaar.bpo-hq.com/published/3a2097b1-1951-8ac4-daff-2c4285f43ca2";
    }

    function resetCounter() {
        count = 0;
        localStorage.setItem("ratingCount", count);
        updateDisplay();
    }

    // عند تحميل الصفحة تحديث البيانات تلقائياً
    window.onload = updateDisplay;
</script>

</body>
</html>
