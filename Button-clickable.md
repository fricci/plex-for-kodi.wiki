There are skin xmls in resources/skins/Main/1080i:

in some xml-s there is a code:

                <control type="button" id="310">
                    <visible>!StringCompare(Window.Property(media),show)</visible>
                    <enable>false</enable>
                    <width max="300">auto</width>
                    <height>65</height>
                    <font>font12</font>
                    <textcolor>FFFFFFFF</textcolor>
                    <focusedcolor>FFFFFFFF</focusedcolor>
                    <disabledcolor>FFFFFFFF</disabledcolor>
                    <align>center</align>
                    <aligny>center</aligny>
                    <texturenofocus>-</texturenofocus>
                    <texturenofocus>-</texturenofocus>
                    <textoffsetx>20</textoffsetx>
                    <textoffsety>0</textoffsety>
                    <label>[UPPERCASE]$INFO[Window.Property(media.type)][/UPPERCASE]</label>
                </control>
                <control type="button" id="312">
                    <visible>StringCompare(Window.Property(media),show)</visible>
                    <width max="300">auto</width>
                    <height>65</height>
                    <font>font12</font>
                    <textcolor>FFFFFFFF</textcolor>
                    <focusedcolor>FF000000</focusedcolor>
                    <disabledcolor>FFFFFFFF</disabledcolor>
                    <align>center</align>
                    <aligny>center</aligny>
                    <texturefocus colordiffuse="FFE5A00D" border="10">script.plex/white-square-rounded.png</texturefocus>
                    <texturenofocus>-</texturenofocus>
                    <textoffsetx>20</textoffsetx>
                    <textoffsety>0</textoffsety>
                    <label>[UPPERCASE]$INFO[Window.Property(media.type)][/UPPERCASE]</label>
                </control>

As it seems, the 'media.type' button only clickable when the media type is 'show'. In every other case, the button is disabled. **That's why the button cannot get focus.**

Firstly, we have to modify the visibility condition. If the media type is 'library', we have to use id 312.

See [[library.py|library.py]] for further tasks.