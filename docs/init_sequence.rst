.. _init_sequence:

#############
init sequence
#############

**pmbootstrap** *init* **sequence step by step in detail.**

.. code-block:: shell

  $ pmbootstrap init



**Work path** to store the builds, change if you don't want to use the default path.

.. code-block:: shell

  $ Work path [/home/you/.local/var/pmbootstrap]:



**Choose the postmarketOS release channel.**

.. code-block:: shell

  $ Channel [edge]:

.. list-table::
   :widths: 30 40 40
   :header-rows: 0

   * - edge:
     - Most devices
     - Occasional breakage
   * - v24.12:
     - Latest release
     - Recommended for best stability
   * - v23.12:
     - Old release
     - (unsupported)



**Vendor** to choose the vendor of the device you are building an image for (you can use the Tab key for auto-completion).


.. code-block:: shell

  $ Vendor [Brand]:

.. list-table::
   :widths: 30 80
   :header-rows: 1

   * - Brand
     - Description
   * - acer
     -
   * - alcatel
     -
   * - generic
     - choose for a generic build
   * - goclever
     -
   * - xiaomi
     -


**Device codename** to choose the model.


.. code-block:: shell

  $ Device codename [model]:

.. list-table::
   :widths: 30 80
   :header-rows: 1

   * - Name
     - Description
   * - aries
     -
   * - armani
     -
   * - begonia
     -
   * - beryllium
     - has 2 touchscreen variants
   * - cactus
     -


**Kernel** to choose for different variants of the model.
(not applicable for every model!)

.. code-block:: shell

  $ Kernel [tianma]:


.. list-table::
   :widths: 30 80
   :header-rows: 1

   * - Kernel
     - Description
   * - ebbg
     - see pocof1 wiki for more info
   * - tianma
     -



**Username [yourname]:** choose a username.

.. code-block:: shell

  $ Username [yourname]:


**Choose the Postmarketos-base-ui-wifi provider.**

.. code-block:: shell

  $ Provider [default]:


.. list-table::
   :widths: 30 80
   :header-rows: 1

   * - Driver
     - Description
   * - wpa_supplicant
     - Use wpa_supplicant as the WiFi backend. (default)
   * - iwd
     - Use iwd as the WiFi backend (but may not work with all devices)



**User interface [ui]:** choose your desktop environment.

.. code-block:: shell

  $ User interface [ui]:

.. list-table::
   :widths: 30 40 40
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - none
     -
     - Bare minimum OS image for testing and manual customization. The "console" UI should be selected if a graphical UI is not desired.
   * - asteroid
     - (Wayland)
     - Smartwatch UI from AsteroidOS
   * - bananui
     - (Wayland)
     - Keypad controlled UI for feature phones
   * - cage
     - (Wayland)
     - Kiosk WM
   * - console
     -
     - Console environment, with no graphical/touch UI
   * - fbkeyboard
     -
     - Plain framebuffer console with touchscreen keyboard support
   * - framebufferphone
     -
     - Minimalist framebuffer menu/keyboard UI accessible via touch/volume keys & compatible scripts
   * - gnome
     - (Wayland)
     - Gnome Shell
   * - gnome-mobile
     - (Wayland)
     - Gnome Shell patched to adapt better to phones (Experimental)
   * - i3wm
     - (X11)
     - Tiling WM (keyboard required)
   * - kodi
     - (GBM)
     - 10-foot UI useful on TV's
   * - lxqt
     - (X11)
     - Lightweight Qt Desktop Environment (stylus recommended)
   * - mate
     - (X11)
     - MATE Desktop Environment, fork of GNOME2 (stylus recommended)
   * - moonlight
     - (Wayland)
     - Open Source PC client for NVIDIA GameStream, as used by the NVIDIA Shield
   * - openbox
     - (X11)
     - A highly configurable and lightweight X11 window manager (keyboard required)
   * - phosh
     - (Wayland)
     - Mobile UI initially developed for the Librem 5
   * - plasma-desktop
     - (X11/Wayland)
     - KDE Desktop Environment (works well with tablets)
   * - plasma-mobile
     - (Wayland)
     - Mobile variant of KDE Plasma (does not run without hardware acceleration)
   * - shelli
     -
     - Plain console with touchscreen gesture support
   * - sway
     - (Wayland)
     - Tiling WM, drop-in replacement for i3wm (DOES NOT RUN WITHOUT HW ACCELERATION!)
   * - sxmo-de-dwm
     -
     - Simple Mobile: Mobile environment based on SXMO and running on dwm
   * - sxmo-de-sway
     -
     - Simple Mobile: Mobile environment based on SXMO and running on sway
   * - weston
     - (Wayland)
     - Reference compositor (demo, not a phone interface)
   * - xfce4
     - (X11)
     - Lightweight desktop (stylus recommended)



**Additional options.**

.. code-block:: shell

  $ Change them? (y/n):

.. list-table::
   :widths: 30 40 40
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - extra free space:
     - 0 MB
     -
   * - boot partition size:
     - 256 MB
     -
   * - parallel jobs:
     - 9
     -
   * - ccache per arch:
     - 5G
     -
   * - sudo timer:
     - False
     -
   * - mirror:
     - http://mirror.postmarketos.org/postmarketos/
     -


**Extra packages:** choose extra packages to be installed to the image.

.. code-block:: shell

  $ Extra packages [ ]:


**Timezone** set timezone to the same as your system.

.. code-block:: shell

  $ Use this timezone instead of GMT? (y/n) [y]:


**Choose your preferred locale.**

.. code-block:: shell

  $ Locale [en_US]:


**Device Hostname.**

.. code-block:: shell

  $ Device hostname (short form, e.g. 'foo') [name]:


**SSH public keys** to copy from your system to the device.

.. code-block:: shell

  $ Would you like to copy these public keys to the device? (y/n) [n]:



**Build outdated packages** to get an up-to-date image.

.. code-block:: shell

  $ Build outdated packages during 'pmbootstrap install'? (y/n) [y]:


**Zap existing chroots** removes all previous built images.

.. code-block:: shell

  $ Zap existing chroots to apply configuration? (y/n) [y]:


