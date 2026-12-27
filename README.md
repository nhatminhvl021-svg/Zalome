package vn.quickcall.zalo

import android.app.Activity
import android.app.AlertDialog
import android.content.Context
import android.content.Intent
import android.content.pm.ShortcutInfo
import android.content.pm.ShortcutManager
import android.graphics.Bitmap
import android.graphics.BitmapFactory
import android.graphics.BitmapShader
import android.graphics.Canvas
import android.graphics.Color
import android.graphics.Paint
import android.graphics.Rect
import android.graphics.Shader
import android.graphics.Typeface
import android.graphics.drawable.GradientDrawable
import android.graphics.drawable.Icon
import android.net.Uri
import android.os.Bundle
import android.provider.ContactsContract
import android.view.Gravity
import android.view.HapticFeedbackConstants
import android.view.ViewGroup
import android.widget.Button
import android.widget.HorizontalScrollView
import android.widget.ImageView
import android.widget.LinearLayout
import android.widget.ScrollView
import android.widget.TextView
import android.widget.Toast
import org.json.JSONArray
import org.json.JSONObject
import java.io.File
import java.io.FileOutputStream
import java.io.InputStream
import java.util.UUID

class MainActivity : Activity() {

    private data class SavedContact(
        val id: String,
        val name: String,
        val phone: String,
        val color: Int
    )

    private val palette = listOf(
        0xFF0068FF.toInt(), // Xanh Zalo
        0xFFD32F2F.toInt(), // Đỏ nổi
        0xFF2E7D32.toInt(), // Xanh lá
        0xFFEF6C00.toInt(), // Cam đậm
        0xFF6A1B9A.toInt(), // Tím đậm
        0xFFC2185B.toInt()  // Hồng đậm
    )

    private val prefsName = "zalo_quick_call_prefs"
    private val keyContacts = "saved_contacts"
    private val keySeniorMode = "senior_mode"

    private var contactName: String = ""
    private var phoneNumber: String = ""
    private var avatar: Bitmap? = null
    private var selectedColor: Int = palette[0]
    private var seniorMode: Boolean = true

    private lateinit var previewImage: ImageView
    private lateinit var statusText: TextView
    private lateinit var colorRow: LinearLayout
    private lateinit var listContainer: LinearLayout
    private lateinit var seniorBtn: Button

    private val pickContact = 1001
    private val pickImage = 1002

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val prefs = getSharedPreferences(prefsName, Context.MODE_PRIVATE)
        seniorMode = prefs.getBoolean(keySeniorMode, true)
        buildScreen()
    }

    private fun dp(value: Int): Int = (value * resources.displayMetrics.density).toInt()

    private fun buildScreen() {
        val scroll = ScrollView(this).apply {
            setBackgroundColor(if (seniorMode) 0xFFFFFDF7.toInt() else 0xFFF5F7FA.toInt())
        }

        val root = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            gravity = Gravity.CENTER_HORIZONTAL
            setPadding(dp(16), dp(20), dp(16), dp(28))
        }

        val heading = TextView(this).apply {
            text = "GỌI NHANH ZALO"
            textSize = if (seniorMode) 28f else 24f
            typeface = Typeface.DEFAULT_BOLD
            setTextColor(0xFF0052CC.toInt())
            gravity = Gravity.CENTER
        }

        val explain = TextView(this).apply {
            text = "Chỉ gọi qua Zalo, không gọi số SIM.\nChạm ảnh ngoài màn hình để mở Zalo ngay."
            textSize = if (seniorMode) 17f else 15f
            setTextColor(0xFF333333.toInt())
            gravity = Gravity.CENTER
            setPadding(0, dp(8), 0, dp(12))
        }

        seniorBtn = styledButton(
            label = if (seniorMode) "CHẾ ĐỘ NGƯỜI GIÀ: BẬT" else "CHẾ ĐỘ NGƯỜI GIÀ: TẮT",
            bgColor = if (seniorMode) 0xFF2E7D32.toInt() else 0xFF607D8B.toInt(),
            textColor = Color.WHITE,
            heightDp = if (seniorMode) 56 else 46,
            textSp = if (seniorMode) 17f else 14f
        ) {
            it.performHapticFeedback(HapticFeedbackConstants.VIRTUAL_KEY)
            seniorMode = !seniorMode
            getSharedPreferences(prefsName, Context.MODE_PRIVATE)
                .edit().putBoolean(keySeniorMode, seniorMode).apply()
            buildScreen()
        }

        // Khung xem trước biểu tượng to
        val previewSize = if (seniorMode) 144 else 112
        previewImage = ImageView(this).apply {
            scaleType = ImageView.ScaleType.FIT_CENTER
        }

        statusText = TextView(this).apply {
            text = if (contactName.isBlank()) {
                "Chưa chọn người liên hệ"
            } else {
                "$contactName\n$phoneNumber"
            }
            textSize = if (seniorMode) 21f else 17f
            typeface = Typeface.DEFAULT_BOLD
            setTextColor(0xFF111111.toInt())
            gravity = Gravity.CENTER
            setPadding(0, dp(10), 0, dp(8))
        }

        val colorTitle = TextView(this).apply {
            text = "Chọn màu biểu tượng:"
            textSize = if (seniorMode) 18f else 15f
            typeface = Typeface.DEFAULT_BOLD
            setTextColor(0xFF222222.toInt())
            gravity = Gravity.START
            setPadding(0, dp(8), 0, dp(6))
        }

        val colorScroll = HorizontalScrollView(this).apply {
            isHorizontalScrollBarEnabled = false
        }
        colorRow = LinearLayout(this).apply {
            orientation = LinearLayout.HORIZONTAL
            gravity = Gravity.CENTER_VERTICAL
            setPadding(dp(2), dp(4), dp(2), dp(4))
        }
        colorScroll.addView(colorRow)
        renderColorSwatches()

        val btnHeight = if (seniorMode) 64 else 52
        val btnTextSize = if (seniorMode) 19f else 16f

        val choose = styledButton("1. CHỌN TỪ DANH BẠ", 0xFF0068FF.toInt(), Color.WHITE, btnHeight, btnTextSize) {
            it.performHapticFeedback(HapticFeedbackConstants.VIRTUAL_KEY)
            val i = Intent(Intent.ACTION_PICK, ContactsContract.Contacts.CONTENT_URI)
            startActivityForResult(i, pickContact)
        }

        val photo = styledButton("2. ĐỔI ẢNH ĐẠI DIỆN", 0xFF1976D2.toInt(), Color.WHITE, btnHeight, btnTextSize) {
            it.performHapticFeedback(HapticFeedbackConstants.VIRTUAL_KEY)
            val i = Intent(Intent.ACTION_GET_CONTENT).apply { type = "image/*" }
            startActivityForResult(i, pickImage)
        }

        val addAndPin = styledButton("3. LƯU & ĐƯA RA MÀN HÌNH", 0xFF2E7D32.toInt(), Color.WHITE, btnHeight + dp(4), btnTextSize) {
            it.performHapticFeedback(HapticFeedbackConstants.VIRTUAL_KEY)
            saveCurrentAndPin()
        }

        val listHeading = TextView(this).apply {
            text = "DANH SÁCH ĐÃ LƯU"
            textSize = if (seniorMode) 22f else 18f
            typeface = Typeface.DEFAULT_BOLD
            setTextColor(0xFF0052CC.toInt())
            gravity = Gravity.CENTER
            setPadding(0, dp(24), 0, dp(8))
        }

        listContainer = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
        }

        val note = TextView(this).apply {
            text = "An toàn: ứng dụng không gọi SIM, không dùng tel: hay ACTION_CALL. Nếu máy chưa cài Zalo, ứng dụng sẽ chỉ báo lỗi."
            textSize = if (seniorMode) 15f else 13f
            setTextColor(0xFF555555.toInt())
            setPadding(dp(4), dp(20), dp(4), 0)
            gravity = Gravity.CENTER
        }

        root.addView(heading, match())
        root.addView(explain, match())
        root.addView(seniorBtn, matchTop(6))
        root.addView(previewImage, LinearLayout.LayoutParams(dp(previewSize), dp(previewSize)).apply {
            topMargin = dp(16)
            gravity = Gravity.CENTER_HORIZONTAL
        })
        root.addView(statusText, match())
        root.addView(colorTitle, match())
        root.addView(colorScroll, match())
        root.addView(choose, matchTop(12))
        root.addView(photo, matchTop(10))
        root.addView(addAndPin, matchTop(10))
        root.addView(listHeading, match())
        root.addView(listContainer, match())
        root.addView(note, match())

        scroll.addView(root)
        setContentView(scroll)

        updatePreview()
        renderSavedList()
    }

    private fun match() = LinearLayout.LayoutParams(
        ViewGroup.LayoutParams.MATCH_PARENT, ViewGroup.LayoutParams.WRAP_CONTENT
    )

    private fun matchTop(topDp: Int) = match().apply { topMargin = dp(topDp) }

    private fun styledButton(
        label: String,
        bgColor: Int,
        textColor: Int,
        heightDp: Int,
        textSp: Float,
        action: (Button) -> Unit
    ): Button = Button(this).apply {
        text = label
        textSize = textSp
        typeface = Typeface.DEFAULT_BOLD
        setTextColor(textColor)
        isAllCaps = false
        minHeight = dp(heightDp)
        setPadding(dp(14), dp(10), dp(14), dp(10))
        background = GradientDrawable().apply {
            setColor(bgColor)
            cornerRadius = dp(14).toFloat()
        }
        setOnClickListener { action(this) }
    }

    private fun renderColorSwatches() {
        colorRow.removeAllViews()
        val swatchSize = if (seniorMode) 52 else 42
        for (color in palette) {
            val btn = TextView(this).apply {
                text = if (color == selectedColor) "✓" else ""
                textSize = if (seniorMode) 22f else 18f
                typeface = Typeface.DEFAULT_BOLD
                setTextColor(Color.WHITE)
                gravity = Gravity.CENTER
                background = GradientDrawable().apply {
                    shape = GradientDrawable.OVAL
                    setColor(color)
                    if (color == selectedColor) {
                        setStroke(dp(4), 0xFF111111.toInt())
                    }
                }
                setOnClickListener {
                    it.performHapticFeedback(HapticFeedbackConstants.VIRTUAL_KEY)
                    selectedColor = color
                    renderColorSwatches()
                    updatePreview()
                }
            }
            val lp = LinearLayout.LayoutParams(dp(swatchSize), dp(swatchSize)).apply {
                marginEnd = dp(12)
            }
            colorRow.addView(btn, lp)
        }
    }

    private fun updatePreview() {
        val iconBmp = buildIconBitmap(contactName.ifBlank { "Z" }, avatar, selectedColor, 256)
        previewImage.setImageBitmap(iconBmp)
    }

    @Deprecated("Legacy activity result API retained for broad device compatibility")
    override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
        super.onActivityResult(requestCode, resultCode, data)
        if (resultCode != Activity.RESULT_OK || data?.data == null) return
        val uri = data.data!!
        when (requestCode) {
            pickContact -> loadContact(uri)
            pickImage -> {
                try {
                    contentResolver.openInputStream(uri)?.use { stream ->
                        avatar = BitmapFactory.decodeStream(stream)?.let { cropSquare(it, 512) }
                    }
                    updatePreview()
                    toast("Đã chọn ảnh đại diện")
                } catch (_: Exception) {
                    toast("Không đọc được ảnh")
                }
            }
        }
    }

    private fun loadContact(uri: Uri) {
        try {
            var id = ""
            var name = ""
            contentResolver.query(
                uri,
                arrayOf(ContactsContract.Contacts._ID, ContactsContract.Contacts.DISPLAY_NAME),
                null, null, null
            )?.use { c ->
                if (c.moveToFirst()) {
                    id = c.getString(0) ?: ""
                    name = c.getString(1) ?: ""
                }
            }
            var number = ""
            contentResolver.query(
                ContactsContract.CommonDataKinds.Phone.CONTENT_URI,
                arrayOf(ContactsContract.CommonDataKinds.Phone.NUMBER),
                "${ContactsContract.CommonDataKinds.Phone.CONTACT_ID}=?",
                arrayOf(id), null
            )?.use { c -> if (c.moveToFirst()) number = c.getString(0) ?: "" }

            if (number.isBlank()) {
                toast("Liên hệ này không có số điện thoại")
                return
            }
            contactName = name.ifBlank { "Người thân" }
            phoneNumber = number.filter { it.isDigit() || it == '+' }
            avatar = loadContactPhoto(id)
            statusText.text = "$contactName\n$phoneNumber"
            updatePreview()
        } catch (_: SecurityException) {
            toast("Vui lòng cấp quyền Danh bạ trong Cài đặt")
        } catch (_: Exception) {
            toast("Không đọc được danh bạ")
        }
    }

    private fun loadContactPhoto(contactId: String): Bitmap? {
        return try {
            val photoUri = Uri.withAppendedPath(ContactsContract.Contacts.CONTENT_URI, contactId)
            val stream: InputStream? = ContactsContract.Contacts.openContactPhotoInputStream(
                contentResolver, photoUri, true
            )
            stream?.use { BitmapFactory.decodeStream(it)?.let { b -> cropSquare(b, 512) } }
        } catch (_: Exception) { null }
    }

    private fun saveCurrentAndPin() {
        if (contactName.isBlank() || phoneNumber.isBlank()) {
            toast("Hãy chọn người liên hệ trước")
            return
        }
        val list = loadSavedContacts().toMutableList()
        val existingIndex = list.indexOfFirst { it.phone == phoneNumber }
        val id = if (existingIndex >= 0) list[existingIndex].id else "zalo_" + UUID.randomUUID().toString()
        val item = SavedContact(id, contactName, phoneNumber, selectedColor)

        if (existingIndex >= 0) {
            list[existingIndex] = item
        } else {
            list.add(0, item)
        }
        saveContactsList(list)

        avatar?.let { saveAvatarToDisk(id, it) }
        renderSavedList()
        createPinnedShortcut(item, avatar)
    }

    private fun createPinnedShortcut(contact: SavedContact, bmp: Bitmap?) {
        val manager = getSystemService(ShortcutManager::class.java)
        if (!manager.isRequestPinShortcutSupported) {
            toast("Điện thoại không hỗ trợ ghim lối tắt. Hãy kiểm tra quyền màn hình chính.")
            return
        }

        val target = buildZaloIntent(contact.phone)
        val iconBitmap = buildIconBitmap(contact.name, bmp, contact.color, 256)
        val shortcut = ShortcutInfo.Builder(this, contact.id)
            .setShortLabel(contact.name.take(12))
            .setLongLabel("Gọi Zalo: ${contact.name}")
            .setIcon(Icon.createWithBitmap(iconBitmap))
            .setIntent(target)
            .build()

        try {
            manager.requestPinShortcut(shortcut, null)
            toast("Đã lưu & gửi yêu cầu thêm biểu tượng. Hãy nhấn Thêm.")
        } catch (_: Exception) {
            toast("Không tạo được lối tắt trên điện thoại này")
        }
    }

    private fun openZaloOnly(phone: String) {
        val intent = buildZaloIntent(phone)
        try {
            startActivity(intent)
        } catch (_: Exception) {
            toast("Không mở được Zalo. Hãy kiểm tra máy đã cài Zalo chưa.")
        }
    }

    private fun buildZaloIntent(phone: String): Intent =
        Intent(Intent.ACTION_VIEW, Uri.parse("https://zalo.me/$phone")).apply {
            setPackage("com.zing.zalo")
            addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
        }

    private fun renderSavedList() {
        listContainer.removeAllViews()
        val contacts = loadSavedContacts()
        if (contacts.isEmpty()) {
            val empty = TextView(this).apply {
                text = "Chưa có ai trong danh sách.\nHãy chọn ở bước 1 → bấm bước 3 để lưu."
                textSize = if (seniorMode) 17f else 15f
                setTextColor(0xFF666666.toInt())
                gravity = Gravity.CENTER
                setPadding(dp(8), dp(12), dp(8), dp(12))
            }
            listContainer.addView(empty, match())
            return
        }

        for (contact in contacts) {
            val savedBmp = loadAvatarFromDisk(contact.id)
            val card = LinearLayout(this).apply {
                orientation = LinearLayout.VERTICAL
                setPadding(dp(12), dp(12), dp(12), dp(12))
                background = GradientDrawable().apply {
                    setColor(Color.WHITE)
                    cornerRadius = dp(16).toFloat()
                    setStroke(dp(3), contact.color)
                }
            }

            val topRow = LinearLayout(this).apply {
                orientation = LinearLayout.HORIZONTAL
                gravity = Gravity.CENTER_VERTICAL
                setOnClickListener {
                    it.performHapticFeedback(HapticFeedbackConstants.VIRTUAL_KEY)
                    openZaloOnly(contact.phone)
                }
            }

            val iconSize = if (seniorMode) 76 else 58
            val iv = ImageView(this).apply {
                setImageBitmap(buildIconBitmap(contact.name, savedBmp, contact.color, 256))
            }

            val textCol = LinearLayout(this).apply {
                orientation = LinearLayout.VERTICAL
                setPadding(dp(14), 0, 0, 0)
            }
            val nameTv = TextView(this).apply {
                text = contact.name
                textSize = if (seniorMode) 24f else 19f
                typeface = Typeface.DEFAULT_BOLD
                setTextColor(0xFF111111.toInt())
            }
            val subTv = TextView(this).apply {
                text = "CHẠM ĐỂ MỞ ZALO • ${contact.phone}"
                textSize = if (seniorMode) 14f else 12f
                typeface = Typeface.DEFAULT_BOLD
                setTextColor(contact.color)
            }
            textCol.addView(nameTv, match())
            textCol.addView(subTv, match())

            topRow.addView(iv, LinearLayout.LayoutParams(dp(iconSize), dp(iconSize)))
            topRow.addView(textCol, LinearLayout.LayoutParams(0, ViewGroup.LayoutParams.WRAP_CONTENT, 1f))

            val actionRow = LinearLayout(this).apply {
                orientation = LinearLayout.HORIZONTAL
                setPadding(0, dp(10), 0, 0)
            }

            val pinBtn = styledButton(
                "GHIM RA MÀN HÌNH",
                contact.color,
                Color.WHITE,
                if (seniorMode) 48 else 40,
                if (seniorMode) 15f else 13f
            ) {
                it.performHapticFeedback(HapticFeedbackConstants.VIRTUAL_KEY)
                createPinnedShortcut(contact, savedBmp)
            }

            val delBtn = styledButton(
                "XÓA",
                0xFFEEEEEE.toInt(),
                0xFFB71C1C.toInt(),
                if (seniorMode) 48 else 40,
                if (seniorMode) 15f else 13f
            ) {
                it.performHapticFeedback(HapticFeedbackConstants.VIRTUAL_KEY)
                confirmDelete(contact)
            }

            actionRow.addView(pinBtn, LinearLayout.LayoutParams(0, ViewGroup.LayoutParams.WRAP_CONTENT, 1f).apply {
                marginEnd = dp(8)
            })
            actionRow.addView(delBtn, LinearLayout.LayoutParams(ViewGroup.LayoutParams.WRAP_CONTENT, ViewGroup.LayoutParams.WRAP_CONTENT))

            card.addView(topRow, match())
            card.addView(actionRow, match())

            listContainer.addView(card, matchTop(12))
        }
    }

    private fun confirmDelete(contact: SavedContact) {
        AlertDialog.Builder(this)
            .setTitle("Xóa liên hệ?")
            .setMessage("Xóa ${contact.name} khỏi danh sách gọi nhanh?")
            .setPositiveButton("Xóa") { _, _ ->
                val list = loadSavedContacts().filterNot { it.id == contact.id }
                saveContactsList(list)
                avatarFile(contact.id).delete()
                renderSavedList()
                toast("Đã xóa ${contact.name}")
            }
            .setNegativeButton("Hủy", null)
            .show()
    }

    private fun loadSavedContacts(): List<SavedContact> {
        val raw = getSharedPreferences(prefsName, Context.MODE_PRIVATE)
            .getString(keyContacts, "[]") ?: "[]"
        val result = mutableListOf<SavedContact>()
        try {
            val arr = JSONArray(raw)
            for (i in 0 until arr.length()) {
                val obj = arr.getJSONObject(i)
                result.add(
                    SavedContact(
                        id = obj.getString("id"),
                        name = obj.getString("name"),
                        phone = obj.getString("phone"),
                        color = obj.optInt("color", palette[0])
                    )
                )
            }
        } catch (_: Exception) {}
        return result
    }

    private fun saveContactsList(list: List<SavedContact>) {
        val arr = JSONArray()
        for (c in list) {
            arr.put(JSONObject().apply {
                put("id", c.id)
                put("name", c.name)
                put("phone", c.phone)
                put("color", c.color)
            })
        }
        getSharedPreferences(prefsName, Context.MODE_PRIVATE)
            .edit().putString(keyContacts, arr.toString()).apply()
    }

    private fun avatarFile(id: String): File = File(filesDir, "avatar_$id.png")

    private fun saveAvatarToDisk(id: String, bmp: Bitmap) {
        try {
            FileOutputStream(avatarFile(id)).use { out ->
                bmp.compress(Bitmap.CompressFormat.PNG, 90, out)
            }
        } catch (_: Exception) {}
    }

    private fun loadAvatarFromDisk(id: String): Bitmap? {
        val f = avatarFile(id)
        return if (f.exists()) BitmapFactory.decodeFile(f.absolutePath) else null
    }

    private fun buildIconBitmap(name: String, photo: Bitmap?, bgColor: Int, size: Int): Bitmap {
        val bmp = Bitmap.createBitmap(size, size, Bitmap.Config.ARGB_8888)
        val canvas = Canvas(bmp)
        val center = size / 2f
        val ringWidth = size * 0.08f
        val paint = Paint(Paint.ANTI_ALIAS_FLAG)

        // Vẽ vòng màu nền bên ngoài để dễ nhận diện theo màu
        paint.color = bgColor
        canvas.drawCircle(center, center, center, paint)

        if (photo != null) {
            val innerSize = (size - ringWidth * 2).toInt().coerceAtLeast(1)
            val scaled = Bitmap.createScaledBitmap(photo, innerSize, innerSize, true)
            val innerBmp = Bitmap.createBitmap(size, size, Bitmap.Config.ARGB_8888)
            val innerCanvas = Canvas(innerBmp)
            innerCanvas.drawBitmap(scaled, ringWidth, ringWidth, null)
            paint.shader = BitmapShader(innerBmp, Shader.TileMode.CLAMP, Shader.TileMode.CLAMP)
            canvas.drawCircle(center, center, center - ringWidth, paint)
            paint.shader = null
        } else {
            paint.color = Color.WHITE
            paint.typeface = Typeface.DEFAULT_BOLD
            paint.textAlign = Paint.Align.CENTER
            val parts = name.trim().split(Regex("\\s+")).filter { it.isNotEmpty() }
            val initials = when {
                parts.size >= 2 -> (parts.first().first().toString() + parts.last().first().toString()).uppercase()
                parts.size == 1 -> parts.first().take(2).uppercase()
                else -> "Z"
            }
            paint.textSize = if (initials.length == 1) size * 0.44f else size * 0.34f
            val bounds = Rect()
            paint.getTextBounds(initials, 0, initials.length, bounds)
            canvas.drawText(initials, center, center - bounds.exactCenterY(), paint)
        }
        return bmp
    }

    private fun cropSquare(source: Bitmap, size: Int): Bitmap {
        val minEdge = minOf(source.width, source.height)
        val x = (source.width - minEdge) / 2
        val y = (source.height - minEdge) / 2
        val square = Bitmap.createBitmap(source, x, y, minEdge, minEdge)
        return Bitmap.createScaledBitmap(square, size, size, true)
    }

    private fun toast(message: String) =
        Toast.makeText(this, message, Toast.LENGTH_LONG).show()
}
