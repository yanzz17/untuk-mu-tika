from IPython.display import HTML, display

html_code = """
<!-- Mengimpor font elegan dari Google Fonts untuk nuansa sastra -->
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">

<div id="ruang-sastra" style="font-family: 'Playfair Display', serif; background: linear-gradient(to bottom, #0f2027, #203a43, #2c5364); padding: 50px 20px; border-radius: 15px; box-shadow: 0 15px 40px rgba(0,0,0,0.5); position: relative; overflow: hidden; min-height: 450px; display: flex; flex-direction: column; justify-content: center; align-items: center; color: #f5f6fa;">
    
    <!-- Bagian 1: Sampul / Tombol Awal -->
    <div id="sampul" style="text-align: center; transition: all 0.8s ease; z-index: 2;">
        <h2 style="font-size: 22px; font-weight: 400; margin-bottom: 30px; letter-spacing: 1px; color: #dcdde1; animation: napas 3s infinite alternate;">
            Ada sebaris sajak yang tertinggal di beranda malam...
        </h2>
        <button onclick="singkapSajak()" style="background: transparent; color: #f5f6fa; border: 1px solid #f5f6fa; padding: 12px 30px; font-size: 16px; font-family: 'Playfair Display', serif; letter-spacing: 2px; cursor: pointer; transition: all 0.4s; border-radius: 4px;">
            MAKNANYA
        </button>
    </div>

    <!-- Bagian 2: Isi Puisi (Tersembunyi di awal) -->
    <div id="isi-puisi" style="display: none; opacity: 0; transition: opacity 1.5s ease; text-align: center; max-width: 600px; z-index: 2;">
        <p style="font-size: 18px; line-height: 2.2; color: #e0e0e0; font-style: italic; margin-bottom: 25px;">
            "Tatkala aksara kehilangan maknanya,<br>
            dan para pelukis kehabisan warnanya,<br>
            aku menemukan keindahan yang utuh pada dirimu Tika."
        </p>
        
        <p style="font-size: 18px; line-height: 2.2; color: #e0e0e0; font-style: italic; margin-bottom: 35px;">
            Bukan sekadar rupa yang menawan netra,<br>
            melainkan jiwamu yang meneduhkan semesta.
        </p>

        <h1 style="font-size: 34px; font-weight: 700; color: #fbc531; text-shadow: 0 0 15px rgba(251, 197, 49, 0.4); animation: pendar 2s infinite alternate;">
            Sungguh, kamu cantik sekali Antika.
        </h1>
    </div>
</div>

<!-- CSS untuk Animasi -->
<style>
    /* Efek hover pada tombol */
    button:hover {
        background: #f5f6fa !important;
        color: #0f2027 !important;
        box-shadow: 0 0 20px rgba(245, 246, 250, 0.5);
    }
    
    @keyframes napas {
        0% { opacity: 0.7; transform: translateY(0); }
        100% { opacity: 1; transform: translateY(-5px); }
    }
    
    @keyframes pendar {
        0% { text-shadow: 0 0 10px rgba(251, 197, 49, 0.2); }
        100% { text-shadow: 0 0 25px rgba(251, 197, 49, 0.8); }
    }

    .cahaya-bintang {
        position: absolute;
        background-color: #ffffff;
        border-radius: 50%;
        pointer-events: none;
        animation: melayang linear forwards;
        z-index: 1;
        box-shadow: 0 0 10px #ffffff;
    }

    @keyframes melayang {
        0% { transform: translateY(100px) scale(0); opacity: 0; }
        50% { opacity: 0.8; }
        100% { transform: translateY(-400px) scale(1.5); opacity: 0; }
    }
</style>

<!-- JavaScript untuk Interaksi -->
<script>
    function singkapSajak() {
        // Menyembunyikan halaman awal
        document.getElementById('sampul').style.display = 'none';
        
        // Memunculkan puisi perlahan
        var puisi = document.getElementById('isi-puisi');
        puisi.style.display = 'block';
        setTimeout(function() {
            puisi.style.opacity = '1';
        }, 100);
        
        // Memulai animasi bintang/kunang-kunang
        setInterval(buatBintang, 250);
    }

    function buatBintang() {
        var ruang = document.getElementById('ruang-sastra');
        var bintang = document.createElement('div');
        bintang.classList.add('cahaya-bintang');
        
        // Ukuran bintang acak antara 1px sampai 4px
        var ukuran = Math.random() * 3 + 1;
        bintang.style.width = ukuran + 'px';
        bintang.style.height = ukuran + 'px';
        
        // Posisi horizontal acak
        bintang.style.left = Math.random() * 100 + '%';
        bintang.style.bottom = '-10px';
        
        // Durasi melayang acak (3 sampai 7 detik)
        bintang.style.animationDuration = (Math.random() * 4 + 3) + 's';
        
        ruang.appendChild(bintang);
        
        // Menghapus elemen setelah animasi selesai agar ringan
        setTimeout(function() {
            bintang.remove();
        }, 7000);
    }
</script>
"""

# Menampilkan antarmuka web di output cell
display(HTML(html_code))
