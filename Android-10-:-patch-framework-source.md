### Use GuidedActionEditText for TvSettings password input
To enable Keyboard enter-key for Wifi password entrance,

Apply following patch under packages/apps/TvSettings

    Settings/res/layout/setup_password_item.xml
    @@ line 35
    -   <EditText
    +   <androidx.leanback.widget.GuidedActionEditText
            android:id="@+id/guidedactions_item_title"
            style="@style/Setup.Action.TextInput"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:focusable="true"
            android:gravity="center_vertical"
            android:imeOptions="actionNext|flagNoExtractUi"
    +       android:inputType="text" />


    -       android:inputType="text">
    -   </EditText>


### Enable SW video decoder
HW video decoder is not ready yet. SW mode could be used by applying following changes
under frameworks/av - with limited size & performance.

    media/libstagefright/colorconversion/SoftwareRenderer.cpp
    @@ line 128 @@ void SoftwareRenderer::resetFormatIfChanged(
         case OMX_TI_COLOR_FormatYUV420Planar:
    +        {
    +            halFormat = HAL_PIXEL_FORMAT_RGBA_8888;
    +            bufWidth = (mCropWidth + 1) & ~1;
    +            bufHeight = (mCropHeight + 1) & ~1;
    +            break;
    +        }
         case OMX_TI_COLOR_FormatYUV420SemiPlanar:
    @@ line 182
             CHECK(mConverter->isValid());
    +    } else if (halFormat == HAL_PIXEL_FORMAT_RGBA_8888 &&
    +            mColorFormat == OMX_COLOR_FormatYUV420Planar) {
    +        mConverter = new https://www.cobalt.dev/development/setup-android.htmlColorConverter(
    +                mColorFormat, OMX_COLOR_Format32BitRGBA8888);
    +        CHECK(mConverter->isValid());https://drive.google.com/file/d/1F62gqo5u6cOvjtSsCScU54EWjPWVMYgZ
         }



    media/codec2/vndk/C2Store.cpp
    @@ line 851 @@ C2PlatformComponentStore::C2PlatformComponentStore()
         //emplace("libcodec2_soft_av1dec_aom.so"); // deprecated for the gav1 implementation
    -    emplace("libcodec2_soft_av1dec_gav1.so");
    -    emplace("libcodec2_soft_avcdec.so");
         emplace("libcodec2_soft_avcenc.so");
    @@ line 873
         emplace("libcodec2_soft_vp8enc.so");
    -    emplace("libcodec2_soft_vp9dec.so");
         emplace("libcodec2_soft_vp9enc.so");

Video decoding could be tested by 'adb install [Cobalt.apk](https://drive.google.com/file/d/1F62gqo5u6cOvjtSsCScU54EWjPWVMYgZ)'

The apk is built from https://www.cobalt.dev/development/setup-android.html