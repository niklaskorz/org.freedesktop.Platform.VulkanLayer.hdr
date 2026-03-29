> [!IMPORTANT]  
> Starting with Nvidia driver version 595, this layer is not needed anymore. If possible, update your drivers instead of installing this layer.

# Vulkan Wayland HDR WSI Layer for Flatpak

[VK_hdr_layer](https://github.com/Zamundaaa/VK_hdr_layer) packaged for Flatpak so you can enjoy HDR in your Heroic/Steam games inside Flatpak.
This is only needed if you are using Nvidia drivers, which do not yet implement `VK_EXT_swapchain_colorspace`.
Mesa implements all required extensions directly and does not need this layer.
If you do not run Heroic or Steam through Flatpak, make sure to install your distribution's package for `VK_hdr_layer` instead!

## Setup

```bash
# Install flatpak builder
flatpak install -y flathub org.flatpak.Builder
# Add flathub repo to user
flatpak remote-add --if-not-exists --user flathub https://dl.flathub.org/repo/flathub.flatpakrepo
# Build and install the Vulkan HDR layer
flatpak run --command=flathub-build org.flatpak.Builder --install org.freedesktop.Platform.VulkanLayer.hdr.yml
```

## Usage

Set `ENABLE_HDR_WSI=1` (along other runtime-specific variables like `PROTON_ENABLE_WAYLAND=1 PROTON_ENABLE_HDR=1` in Proton GE / Proton CachyOS) for the game you want to display in HDR.
In Heroic, you can just activate these through the "Enable Wine-Wayland" and "Enable HDR" checkboxes, but you still have to set the `ENABLE_HDR_WSI=1`  environment variable manually (either per game or on the Heroic flatpak itself, e.g., through [Flatseal](https://flathub.org/en/apps/com.github.tchx84.Flatseal)).
