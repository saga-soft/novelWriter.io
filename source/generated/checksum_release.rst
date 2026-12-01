Checksum Files
--------------

Checksum files are released alongside the packages. These files can be used to verify the downloaded package.

* **Linux AppImage:** :octicon:`download` `Checksum File <https://github.com/saga-soft/novelWriter/releases/download/v26.3/novelwriter-26.3-x86_64.AppImage.sha256>`__
* **Linux Flatpak:** :octicon:`download` `Checksum File <https://github.com/saga-soft/novelWriter/releases/download/v26.3/novelwriter-26.3-linux.flatpak.sha256>`__
* **Windows Installer:** :octicon:`download` `Checksum File <https://github.com/saga-soft/novelWriter/releases/download/v26.3/novelwriter-26.3-amd64-setup.exe.sha256>`__
* **MacOS DMG Image (Apple Silicon):** :octicon:`download` `Checksum File <https://github.com/saga-soft/novelWriter/releases/download/v26.3/novelwriter-26.3-aarch64.dmg.sha256>`__

.. rubric:: Verify the Checksum

.. tab-set::

   .. tab-item:: Linux

      | :octicon:`chevron-right` Download the corresponding Checksum File to the same location
      | :octicon:`chevron-right` Run one of the commands below in a terminal window in the same folder

      .. code-block:: bash

         shasum -c novelwriter-26.3-x86_64.AppImage.sha256
         shasum -c novelwriter-26.3-linux.flatpak.sha256

   .. tab-item:: Windows

      | :octicon:`chevron-right` Run the following command in PowerShell from the same folder
      | :octicon:`chevron-right` Check the Hash value against the value displayed above

      .. code-block:: powershell

         Get-FileHash -Algorithm SHA256 novelwriter-26.3-amd64-setup.exe | Format-List

   .. tab-item:: MacOS

      | :octicon:`chevron-right` Download the corresponding Checksum File to the same location
      | :octicon:`chevron-right` Run the command below in a terminal window in the same folder

      .. code-block:: bash

         shasum -c novelwriter-26.3-aarch64.dmg.sha256
