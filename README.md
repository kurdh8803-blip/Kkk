<div id="page1" style="display: block; text-align: center;">
    <h1>بەخێربێی بۆ لانە ستی</h1>
    <button onclick="showPage(2)" style="padding: 20px; width: 200px;">دەستپێکردن</button>
</div>

<div id="page2" style="display: none; text-align: center;">
    <h1>ئەمە لاپەڕەی دووەمە</h1>
    <button onclick="showPage(1)">گەڕانەوە</button>
</div>

<script>
    function showPage(num) {
        // شاردنەوەی هەموو لاپەڕەکان
        document.getElementById('page1').style.display = 'none';
        document.getElementById('page2').style.display = 'none';
        
        // پیشاندانی ئەو لاپەڕەیەی کە دەمانەوێت
        document.getElementById('page' + num).style.display = 'block';
    }
</script>
