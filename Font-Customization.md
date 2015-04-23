Please see the issue on [#30](https://github.com/madcyph3r/AdvancedMaterialDrawer/pull/30)

Updated to generic textview support. now it allows the to use custom textview support with custom layout the declared in the style.xml
```xml

 <style name="MySectionTheme">
        <item name="sectionColorIcon">#3A74C5</item>
        <item name="sectionColorText">#3A74C5</item>
        <item name="sectionColorNotification">#3A74C5</item>
        <item name="sectionBackgroundColorPressed">#dbcbbc</item>
        <item name="sectionBackgroundColorSelected">#feacff</item>
        <item name="sectionBackgroundColor">#b9faff</item>
        <item name="sectionRippleColor">#f89d54</item>
        <item name="section_item_layout">@layout/layout_material_section</item>
    </style>

```

then i create a layout xml called layout_material_section.xml in the layout folder.

```xml
<?xml version="1.0" encoding="utf-8"?>
<de.madcyph3r.materialnavigationdrawer.ripple.MaterialRippleLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:pixlui="http://schemas.android.com/apk/com"
    android:id="@+id/section_ripple"
    app:mrl_rippleOverlay="true"
    app:mrl_rippleColor="#000000"
    app:mrl_rippleHover="true"
    android:layout_width="match_parent"
    android:layout_height="wrap_content">

    <RelativeLayout
        android:id="@+id/section_relative_layout"
        android:layout_width="match_parent"
        android:layout_height="48dp"
        android:clickable="true"
        android:focusable="true"
        android:foreground="?android:attr/selectableItemBackground"
        android:orientation="horizontal">

        <com.neopixl.pixlui.components.textview.TextView
            android:id="@+id/section_text"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_centerVertical="true"
            android:layout_marginLeft="16dp"
            android:layout_marginRight="8dp"
            android:layout_toLeftOf="@+id/section_notification"
            android:layout_toStartOf="@+id/section_notification"
            android:textAppearance="@style/TextAppearance.AppCompat.Body2"
            android:textColor="@android:color/black"
            android:textSize="@dimen/sectionSize"
            pixlui:typeface="Montserrat-Regular.ttf" />

        <com.neopixl.pixlui.components.textview.TextView
            android:id="@+id/section_notification"
            android:layout_width="40dp"
            android:layout_height="wrap_content"
            android:layout_alignParentRight="true"
            android:layout_centerVertical="true"
            android:layout_marginRight="8dp"
            android:gravity="center_horizontal"
            android:lines="1"
            android:maxLength="3"
            android:textColor="@android:color/black"
            android:textSize="@dimen/sectionNotificationSize"
            android:textStyle="bold"
            pixlui:typeface="Montserrat-Regular.ttf" />


    </RelativeLayout>
</de.madcyph3r.materialnavigationdrawer.ripple.MaterialRippleLayout>
```
