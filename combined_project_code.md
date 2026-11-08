# Complete Project Codebase
Generated on: Sun Nov  8 11:10:33 UTC 2026

## File: data/devices.json
````json
{
  "x86_generic": {
    "name": "[x86] 標準軟路由 / 工控機 (N100, J4125) / 虛擬機 (PVE, ESXi, PC)",
    "target": "x86/64",
    "profile": "generic"
  },
  "x86_legacy": {
    "name": "[x86] 傳統 BIOS 引導舊主機 (Legacy MBR)",
    "target": "x86/64",
    "profile": "legacy"
  },
  "nanopi_r2s": {
    "name": "[友善] NanoPi R2S (雙千兆經典軟路由)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r2s"
  },
  "nanopi_r2c": {
    "name": "[友善] NanoPi R2C (雙千兆軟路由)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r2c"
  },
  "nanopi_r4s": {
    "name": "[友善] NanoPi R4S (RK3399 高效軟路由)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r4s"
  },
  "nanopi_r4se": {
    "name": "[友善] NanoPi R4SE (內建 eMMC 高效軟路由)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r4se"
  },
  "nanopi_r5s": {
    "name": "[友善] NanoPi R5S (三網口 雙 2.5G 軟路由)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r5s"
  },
  "nanopi_r5c": {
    "name": "[友善] NanoPi R5C (雙 2.5G 迷你軟路由)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r5c"
  },
  "nanopi_r6s": {
    "name": "[友善] NanoPi R6S (RK3588 雙 2.5G 旗艦軟路由)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r6s"
  },
  "nanopi_r6c": {
    "name": "[友善] NanoPi R6C (RK3588 旗艦軟路由)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r6c"
  },
  "rpi_4": {
    "name": "[樹莓派] Raspberry Pi 4 Model B / CM4",
    "target": "bcm27xx/bcm2711",
    "profile": "rpi-4"
  },
  "rpi_5": {
    "name": "[樹莓派] Raspberry Pi 5 (新一代高效單板電腦)",
    "target": "bcm27xx/bcm2712",
    "profile": "rpi-5"
  },
  "rpi_3": {
    "name": "[樹莓派] Raspberry Pi 3 Model B / B+",
    "target": "bcm27xx/bcm2710",
    "profile": "rpi-3"
  },
  "redmi_ax6000": {
    "name": "[紅米] Redmi AX6000 (MT7986 旗艦家用路由)",
    "target": "mediatek/filogic",
    "profile": "xiaomi_redmi-router-ax6000"
  },
  "xiaomi_ax3000t": {
    "name": "[小米] 小米路由器 AX3000T (高 CP 值 Wi-Fi 6)",
    "target": "mediatek/filogic",
    "profile": "xiaomi_mi-router-ax3000t"
  },
  "xiaomi_wr30u": {
    "name": "[小米] 小米路由器 WR30U (一般版 / 電信運營商版)",
    "target": "mediatek/filogic",
    "profile": "xiaomi_mi-router-wr30u"
  },
  "redmi_ax3200": {
    "name": "[紅米] Redmi AX3200 / 小米 AX6S",
    "target": "mediatek/mt7622",
    "profile": "xiaomi_redmi-router-ax3200"
  },
  "xiaomi_4a_gigabit": {
    "name": "[小米] 小米路由器 4A 千兆版 (MT7621)",
    "target": "ramips/mt7621",
    "profile": "xiaomi_mi-router-4a-gigabit"
  },
  "glinet_mt3000": {
    "name": "[GL.iNet] GL-MT3000 (Beryl AX 便攜旅行路由)",
    "target": "mediatek/filogic",
    "profile": "glinet_gl-mt3000"
  },
  "glinet_mt6000": {
    "name": "[GL.iNet] GL-MT6000 (Flint 2 雙 2.5G 旗艦路由)",
    "target": "mediatek/filogic",
    "profile": "glinet_gl-mt6000"
  },
  "glinet_mt2500": {
    "name": "[GL.iNet] GL-MT2500 / MT2500A (Brume 2 雙網口網關)",
    "target": "mediatek/filogic",
    "profile": "glinet_gl-mt2500"
  },
  "glinet_axt1800": {
    "name": "[GL.iNet] GL-AXT1800 (Slate AX 三頻旅行路由)",
    "target": "ipq807x/generic",
    "profile": "glinet_gl-axt1800"
  },
  "glinet_ax1800": {
    "name": "[GL.iNet] GL-AX1800 (Flint 雙頻 Wi-Fi 6 路由)",
    "target": "ipq807x/generic",
    "profile": "glinet_gl-ax1800"
  },
  "asus_tuf_ax4200": {
    "name": "[華碩 ASUS] asus_tuf-ax4200 (mediatek/filogic)",
    "target": "mediatek/filogic",
    "profile": "asus_tuf-ax4200"
  },
  "tplink_xdr6088": {
    "name": "[TP-Link] TL-XDR6088 (雙 2.5G 旗艦 Wi-Fi 6)",
    "target": "mediatek/filogic",
    "profile": "tplink_tl-xdr6088"
  },
  "qihoo_360t7": {
    "name": "[360] qihoo_360t7 (mediatek/filogic)",
    "target": "mediatek/filogic",
    "profile": "qihoo_360t7"
  },
  "jcg_q30pro": {
    "name": "[捷稀] JCG Q30 Pro (MT7981 Wi-Fi 6)",
    "target": "mediatek/filogic",
    "profile": "jcg_q30-pro"
  },
  "phicomm_k2p": {
    "name": "[斐訊] Phicomm K2P (MT7621 經典千兆神機)",
    "target": "ramips/mt7621",
    "profile": "phicomm_k2p"
  },
  "asus_rt_ac3100": {
    "name": "[華碩 ASUS] asus_rt-ac3100 (bcm53xx/generic)",
    "target": "bcm53xx/generic",
    "profile": "asus_rt-ac3100"
  },
  "asus_rt_ac56u": {
    "name": "[華碩 ASUS] asus_rt-ac56u (bcm53xx/generic)",
    "target": "bcm53xx/generic",
    "profile": "asus_rt-ac56u"
  },
  "asus_rt_ac68u": {
    "name": "[華碩 ASUS] asus_rt-ac68u (bcm53xx/generic)",
    "target": "bcm53xx/generic",
    "profile": "asus_rt-ac68u"
  },
  "asus_rt_ac87u": {
    "name": "[華碩 ASUS] asus_rt-ac87u (bcm53xx/generic)",
    "target": "bcm53xx/generic",
    "profile": "asus_rt-ac87u"
  },
  "asus_rt_ac88u": {
    "name": "[華碩 ASUS] asus_rt-ac88u (bcm53xx/generic)",
    "target": "bcm53xx/generic",
    "profile": "asus_rt-ac88u"
  },
  "asus_rt_n18u": {
    "name": "[華碩 ASUS] asus_rt-n18u (bcm53xx/generic)",
    "target": "bcm53xx/generic",
    "profile": "asus_rt-n18u"
  },
  "xiaomi_redmi_router_ax6s": {
    "name": "[小米] xiaomi_redmi-router-ax6s (mediatek/mt7622)",
    "target": "mediatek/mt7622",
    "profile": "xiaomi_redmi-router-ax6s"
  },
  "asus_rt_ax59u": {
    "name": "[華碩 ASUS] asus_rt-ax59u (mediatek/filogic)",
    "target": "mediatek/filogic",
    "profile": "asus_rt-ax59u"
  },
  "asus_tuf_ax6000": {
    "name": "[華碩 ASUS] asus_tuf-ax6000 (mediatek/filogic)",
    "target": "mediatek/filogic",
    "profile": "asus_tuf-ax6000"
  },
  "glinet_gl_mt2500": {
    "name": "[GL.iNet] GL-MT2500 / MT2500A (Brume 2 雙網口網關)",
    "target": "mediatek/filogic",
    "profile": "glinet_gl-mt2500"
  },
  "glinet_gl_mt3000": {
    "name": "[GL.iNet] GL-MT3000 (Beryl AX 便攜旅行路由)",
    "target": "mediatek/filogic",
    "profile": "glinet_gl-mt3000"
  },
  "glinet_gl_mt6000": {
    "name": "[GL.iNet] GL-MT6000 (Flint 2 雙 2.5G 旗艦路由)",
    "target": "mediatek/filogic",
    "profile": "glinet_gl-mt6000"
  },
  "glinet_gl_x3000": {
    "name": "[GL.iNet] glinet_gl-x3000 (mediatek/filogic)",
    "target": "mediatek/filogic",
    "profile": "glinet_gl-x3000"
  },
  "glinet_gl_xe3000": {
    "name": "[GL.iNet] glinet_gl-xe3000 (mediatek/filogic)",
    "target": "mediatek/filogic",
    "profile": "glinet_gl-xe3000"
  },
  "xiaomi_mi_router_ax3000t": {
    "name": "[小米] 小米路由器 AX3000T (高 CP 值 Wi-Fi 6)",
    "target": "mediatek/filogic",
    "profile": "xiaomi_mi-router-ax3000t"
  },
  "xiaomi_mi_router_ax3000t_ubootmod": {
    "name": "[小米] xiaomi_mi-router-ax3000t-ubootmod (mediatek/filogic)",
    "target": "mediatek/filogic",
    "profile": "xiaomi_mi-router-ax3000t-ubootmod"
  },
  "xiaomi_mi_router_wr30u_stock": {
    "name": "[小米] xiaomi_mi-router-wr30u-stock (mediatek/filogic)",
    "target": "mediatek/filogic",
    "profile": "xiaomi_mi-router-wr30u-stock"
  },
  "xiaomi_mi_router_wr30u_ubootmod": {
    "name": "[小米] xiaomi_mi-router-wr30u-ubootmod (mediatek/filogic)",
    "target": "mediatek/filogic",
    "profile": "xiaomi_mi-router-wr30u-ubootmod"
  },
  "xiaomi_redmi_router_ax6000_stock": {
    "name": "[小米] xiaomi_redmi-router-ax6000-stock (mediatek/filogic)",
    "target": "mediatek/filogic",
    "profile": "xiaomi_redmi-router-ax6000-stock"
  },
  "xiaomi_redmi_router_ax6000_ubootmod": {
    "name": "[小米] xiaomi_redmi-router-ax6000-ubootmod (mediatek/filogic)",
    "target": "mediatek/filogic",
    "profile": "xiaomi_redmi-router-ax6000-ubootmod"
  },
  "asus_onhub": {
    "name": "[華碩 ASUS] asus_onhub (ipq806x/chromium)",
    "target": "ipq806x/chromium",
    "profile": "asus_onhub"
  },
  "xiaomi_mi_router_hd": {
    "name": "[小米] xiaomi_mi-router-hd (ipq806x/generic)",
    "target": "ipq806x/generic",
    "profile": "xiaomi_mi-router-hd"
  },
  "rpi_2": {
    "name": "[樹莓派] rpi-2 (bcm27xx/bcm2709)",
    "target": "bcm27xx/bcm2709",
    "profile": "rpi-2"
  },
  "rpi": {
    "name": "[樹莓派] rpi (bcm27xx/bcm2708)",
    "target": "bcm27xx/bcm2708",
    "profile": "rpi"
  },
  "friendlyarm_nanopc_t4": {
    "name": "[友善 NanoPi] friendlyarm_nanopc-t4 (rockchip/armv8)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopc-t4"
  },
  "friendlyarm_nanopc_t6": {
    "name": "[友善 NanoPi] friendlyarm_nanopc-t6 (rockchip/armv8)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopc-t6"
  },
  "friendlyarm_nanopi_r2c": {
    "name": "[友善] NanoPi R2C (雙千兆軟路由)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r2c"
  },
  "friendlyarm_nanopi_r2c_plus": {
    "name": "[友善 NanoPi] friendlyarm_nanopi-r2c-plus (rockchip/armv8)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r2c-plus"
  },
  "friendlyarm_nanopi_r2s": {
    "name": "[友善] NanoPi R2S (雙千兆經典軟路由)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r2s"
  },
  "friendlyarm_nanopi_r3s": {
    "name": "[友善 NanoPi] friendlyarm_nanopi-r3s (rockchip/armv8)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r3s"
  },
  "friendlyarm_nanopi_r4s": {
    "name": "[友善] NanoPi R4S (RK3399 高效軟路由)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r4s"
  },
  "friendlyarm_nanopi_r4s_enterprise": {
    "name": "[友善 NanoPi] friendlyarm_nanopi-r4s-enterprise (rockchip/armv8)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r4s-enterprise"
  },
  "friendlyarm_nanopi_r4se": {
    "name": "[友善] NanoPi R4SE (內建 eMMC 高效軟路由)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r4se"
  },
  "friendlyarm_nanopi_r5c": {
    "name": "[友善] NanoPi R5C (雙 2.5G 迷你軟路由)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r5c"
  },
  "friendlyarm_nanopi_r5s": {
    "name": "[友善] NanoPi R5S (三網口 雙 2.5G 軟路由)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r5s"
  },
  "friendlyarm_nanopi_r6c": {
    "name": "[友善] NanoPi R6C (RK3588 旗艦軟路由)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r6c"
  },
  "friendlyarm_nanopi_r6s": {
    "name": "[友善] NanoPi R6S (RK3588 雙 2.5G 旗艦軟路由)",
    "target": "rockchip/armv8",
    "profile": "friendlyarm_nanopi-r6s"
  },
  "glinet_gl_mv1000": {
    "name": "[GL.iNet] glinet_gl-mv1000 (mvebu/cortexa53)",
    "target": "mvebu/cortexa53",
    "profile": "glinet_gl-mv1000"
  },
  "asus_rt_ax89x": {
    "name": "[Asus] asus_rt-ax89x (qualcommax/ipq807x)",
    "target": "qualcommax/ipq807x",
    "profile": "asus_rt-ax89x"
  },
  "redmi_ax6": {
    "name": "[紅米] redmi_ax6 (qualcommax/ipq807x)",
    "target": "qualcommax/ipq807x",
    "profile": "redmi_ax6"
  },
  "redmi_ax6_stock": {
    "name": "[紅米] redmi_ax6-stock (qualcommax/ipq807x)",
    "target": "qualcommax/ipq807x",
    "profile": "redmi_ax6-stock"
  },
  "xiaomi_ax3600": {
    "name": "[小米] xiaomi_ax3600 (qualcommax/ipq807x)",
    "target": "qualcommax/ipq807x",
    "profile": "xiaomi_ax3600"
  },
  "xiaomi_ax3600_stock": {
    "name": "[小米] xiaomi_ax3600-stock (qualcommax/ipq807x)",
    "target": "qualcommax/ipq807x",
    "profile": "xiaomi_ax3600-stock"
  },
  "xiaomi_ax9000": {
    "name": "[小米] xiaomi_ax9000 (qualcommax/ipq807x)",
    "target": "qualcommax/ipq807x",
    "profile": "xiaomi_ax9000"
  },
  "asus_rp_n53": {
    "name": "[華碩 ASUS] asus_rp-n53 (ramips/mt7620)",
    "target": "ramips/mt7620",
    "profile": "asus_rp-n53"
  },
  "asus_rt_ac51u": {
    "name": "[華碩 ASUS] asus_rt-ac51u (ramips/mt7620)",
    "target": "ramips/mt7620",
    "profile": "asus_rt-ac51u"
  },
  "asus_rt_ac54u": {
    "name": "[華碩 ASUS] asus_rt-ac54u (ramips/mt7620)",
    "target": "ramips/mt7620",
    "profile": "asus_rt-ac54u"
  },
  "asus_rt_n14u": {
    "name": "[華碩 ASUS] asus_rt-n14u (ramips/mt7620)",
    "target": "ramips/mt7620",
    "profile": "asus_rt-n14u"
  },
  "glinet_gl_mt300a": {
    "name": "[GL.iNet] glinet_gl-mt300a (ramips/mt7620)",
    "target": "ramips/mt7620",
    "profile": "glinet_gl-mt300a"
  },
  "glinet_gl_mt300n": {
    "name": "[GL.iNet] glinet_gl-mt300n (ramips/mt7620)",
    "target": "ramips/mt7620",
    "profile": "glinet_gl-mt300n"
  },
  "glinet_gl_mt750": {
    "name": "[GL.iNet] glinet_gl-mt750 (ramips/mt7620)",
    "target": "ramips/mt7620",
    "profile": "glinet_gl-mt750"
  },
  "xiaomi_miwifi_mini": {
    "name": "[小米] xiaomi_miwifi-mini (ramips/mt7620)",
    "target": "ramips/mt7620",
    "profile": "xiaomi_miwifi-mini"
  },
  "asus_rt_ac1200": {
    "name": "[華碩 ASUS] asus_rt-ac1200 (ramips/mt76x8)",
    "target": "ramips/mt76x8",
    "profile": "asus_rt-ac1200"
  },
  "asus_rt_ac1200_v2": {
    "name": "[華碩 ASUS] asus_rt-ac1200-v2 (ramips/mt76x8)",
    "target": "ramips/mt76x8",
    "profile": "asus_rt-ac1200-v2"
  },
  "asus_rt_n12_vp_b1": {
    "name": "[華碩 ASUS] asus_rt-n12-vp-b1 (ramips/mt76x8)",
    "target": "ramips/mt76x8",
    "profile": "asus_rt-n12-vp-b1"
  },
  "glinet_gl_mt300n_v2": {
    "name": "[GL.iNet] glinet_gl-mt300n-v2 (ramips/mt76x8)",
    "target": "ramips/mt76x8",
    "profile": "glinet_gl-mt300n-v2"
  },
  "glinet_microuter_n300": {
    "name": "[GL.iNet] glinet_microuter-n300 (ramips/mt76x8)",
    "target": "ramips/mt76x8",
    "profile": "glinet_microuter-n300"
  },
  "glinet_vixmini": {
    "name": "[GL.iNet] glinet_vixmini (ramips/mt76x8)",
    "target": "ramips/mt76x8",
    "profile": "glinet_vixmini"
  },
  "xiaomi_mi_ra75": {
    "name": "[小米] xiaomi_mi-ra75 (ramips/mt76x8)",
    "target": "ramips/mt76x8",
    "profile": "xiaomi_mi-ra75"
  },
  "xiaomi_mi_router_4a_100m": {
    "name": "[小米] xiaomi_mi-router-4a-100m (ramips/mt76x8)",
    "target": "ramips/mt76x8",
    "profile": "xiaomi_mi-router-4a-100m"
  },
  "xiaomi_mi_router_4a_100m_intl": {
    "name": "[小米] xiaomi_mi-router-4a-100m-intl (ramips/mt76x8)",
    "target": "ramips/mt76x8",
    "profile": "xiaomi_mi-router-4a-100m-intl"
  },
  "xiaomi_mi_router_4a_100m_intl_v2": {
    "name": "[小米] xiaomi_mi-router-4a-100m-intl-v2 (ramips/mt76x8)",
    "target": "ramips/mt76x8",
    "profile": "xiaomi_mi-router-4a-100m-intl-v2"
  },
  "xiaomi_mi_router_4c": {
    "name": "[小米] xiaomi_mi-router-4c (ramips/mt76x8)",
    "target": "ramips/mt76x8",
    "profile": "xiaomi_mi-router-4c"
  },
  "xiaomi_miwifi_3c": {
    "name": "[小米] xiaomi_miwifi-3c (ramips/mt76x8)",
    "target": "ramips/mt76x8",
    "profile": "xiaomi_miwifi-3c"
  },
  "xiaomi_miwifi_nano": {
    "name": "[小米] xiaomi_miwifi-nano (ramips/mt76x8)",
    "target": "ramips/mt76x8",
    "profile": "xiaomi_miwifi-nano"
  },
  "asus_rp_ac56": {
    "name": "[華碩 ASUS] asus_rp-ac56 (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "asus_rp-ac56"
  },
  "asus_rp_ac87": {
    "name": "[華碩 ASUS] asus_rp-ac87 (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "asus_rp-ac87"
  },
  "asus_rt_ac57u_v1": {
    "name": "[華碩 ASUS] asus_rt-ac57u-v1 (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "asus_rt-ac57u-v1"
  },
  "asus_rt_ac65p": {
    "name": "[華碩 ASUS] asus_rt-ac65p (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "asus_rt-ac65p"
  },
  "asus_rt_ac85p": {
    "name": "[華碩 ASUS] asus_rt-ac85p (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "asus_rt-ac85p"
  },
  "asus_rt_ax53u": {
    "name": "[華碩 ASUS] asus_rt-ax53u (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "asus_rt-ax53u"
  },
  "asus_rt_ax54": {
    "name": "[華碩 ASUS] asus_rt-ax54 (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "asus_rt-ax54"
  },
  "asus_rt_n56u_b1": {
    "name": "[華碩 ASUS] asus_rt-n56u-b1 (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "asus_rt-n56u-b1"
  },
  "glinet_gl_mt1300": {
    "name": "[GL.iNet] glinet_gl-mt1300 (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "glinet_gl-mt1300"
  },
  "xiaomi_mi_router_3_pro": {
    "name": "[小米] xiaomi_mi-router-3-pro (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "xiaomi_mi-router-3-pro"
  },
  "xiaomi_mi_router_3g": {
    "name": "[小米] xiaomi_mi-router-3g (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "xiaomi_mi-router-3g"
  },
  "xiaomi_mi_router_3g_v2": {
    "name": "[小米] xiaomi_mi-router-3g-v2 (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "xiaomi_mi-router-3g-v2"
  },
  "xiaomi_mi_router_4": {
    "name": "[小米] xiaomi_mi-router-4 (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "xiaomi_mi-router-4"
  },
  "xiaomi_mi_router_4a_gigabit": {
    "name": "[小米] 小米路由器 4A 千兆版 (MT7621)",
    "target": "ramips/mt7621",
    "profile": "xiaomi_mi-router-4a-gigabit"
  },
  "xiaomi_mi_router_4a_gigabit_v2": {
    "name": "[小米] xiaomi_mi-router-4a-gigabit-v2 (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "xiaomi_mi-router-4a-gigabit-v2"
  },
  "xiaomi_mi_router_ac2100": {
    "name": "[小米] xiaomi_mi-router-ac2100 (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "xiaomi_mi-router-ac2100"
  },
  "xiaomi_mi_router_cr6606": {
    "name": "[小米] xiaomi_mi-router-cr6606 (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "xiaomi_mi-router-cr6606"
  },
  "xiaomi_mi_router_cr6608": {
    "name": "[小米] xiaomi_mi-router-cr6608 (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "xiaomi_mi-router-cr6608"
  },
  "xiaomi_mi_router_cr6609": {
    "name": "[小米] xiaomi_mi-router-cr6609 (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "xiaomi_mi-router-cr6609"
  },
  "xiaomi_redmi_router_ac2100": {
    "name": "[小米] xiaomi_redmi-router-ac2100 (ramips/mt7621)",
    "target": "ramips/mt7621",
    "profile": "xiaomi_redmi-router-ac2100"
  },
  "asus_map_ac2200": {
    "name": "[華碩 ASUS] asus_map-ac2200 (ipq40xx/generic)",
    "target": "ipq40xx/generic",
    "profile": "asus_map-ac2200"
  },
  "asus_rt_ac42u": {
    "name": "[華碩 ASUS] asus_rt-ac42u (ipq40xx/generic)",
    "target": "ipq40xx/generic",
    "profile": "asus_rt-ac42u"
  },
  "asus_rt_ac58u": {
    "name": "[華碩 ASUS] asus_rt-ac58u (ipq40xx/generic)",
    "target": "ipq40xx/generic",
    "profile": "asus_rt-ac58u"
  },
  "glinet_gl_a1300": {
    "name": "[GL.iNet] glinet_gl-a1300 (ipq40xx/generic)",
    "target": "ipq40xx/generic",
    "profile": "glinet_gl-a1300"
  },
  "glinet_gl_ap1300": {
    "name": "[GL.iNet] glinet_gl-ap1300 (ipq40xx/generic)",
    "target": "ipq40xx/generic",
    "profile": "glinet_gl-ap1300"
  },
  "glinet_gl_b1300": {
    "name": "[GL.iNet] glinet_gl-b1300 (ipq40xx/generic)",
    "target": "ipq40xx/generic",
    "profile": "glinet_gl-b1300"
  },
  "glinet_gl_b2200": {
    "name": "[GL.iNet] glinet_gl-b2200 (ipq40xx/generic)",
    "target": "ipq40xx/generic",
    "profile": "glinet_gl-b2200"
  },
  "friendlyarm_nanopi_neo_plus2": {
    "name": "[友善 NanoPi] friendlyarm_nanopi-neo-plus2 (sunxi/cortexa53)",
    "target": "sunxi/cortexa53",
    "profile": "friendlyarm_nanopi-neo-plus2"
  },
  "friendlyarm_nanopi_neo2": {
    "name": "[友善 NanoPi] friendlyarm_nanopi-neo2 (sunxi/cortexa53)",
    "target": "sunxi/cortexa53",
    "profile": "friendlyarm_nanopi-neo2"
  },
  "friendlyarm_nanopi_r1s_h5": {
    "name": "[友善 NanoPi] friendlyarm_nanopi-r1s-h5 (sunxi/cortexa53)",
    "target": "sunxi/cortexa53",
    "profile": "friendlyarm_nanopi-r1s-h5"
  },
  "friendlyarm_nanopi_m1_plus": {
    "name": "[友善 NanoPi] friendlyarm_nanopi-m1-plus (sunxi/cortexa7)",
    "target": "sunxi/cortexa7",
    "profile": "friendlyarm_nanopi-m1-plus"
  },
  "friendlyarm_nanopi_neo": {
    "name": "[友善 NanoPi] friendlyarm_nanopi-neo (sunxi/cortexa7)",
    "target": "sunxi/cortexa7",
    "profile": "friendlyarm_nanopi-neo"
  },
  "friendlyarm_nanopi_neo_air": {
    "name": "[友善 NanoPi] friendlyarm_nanopi-neo-air (sunxi/cortexa7)",
    "target": "sunxi/cortexa7",
    "profile": "friendlyarm_nanopi-neo-air"
  },
  "friendlyarm_nanopi_r1": {
    "name": "[友善 NanoPi] friendlyarm_nanopi-r1 (sunxi/cortexa7)",
    "target": "sunxi/cortexa7",
    "profile": "friendlyarm_nanopi-r1"
  },
  "friendlyarm_zeropi": {
    "name": "[友善 NanoPi] friendlyarm_zeropi (sunxi/cortexa7)",
    "target": "sunxi/cortexa7",
    "profile": "friendlyarm_zeropi"
  },
  "glinet_gl_ar300m_nand": {
    "name": "[GL.iNet] glinet_gl-ar300m-nand (ath79/nand)",
    "target": "ath79/nand",
    "profile": "glinet_gl-ar300m-nand"
  },
  "glinet_gl_ar300m_nor": {
    "name": "[GL.iNet] glinet_gl-ar300m-nor (ath79/nand)",
    "target": "ath79/nand",
    "profile": "glinet_gl-ar300m-nor"
  },
  "glinet_gl_ar750s_nor": {
    "name": "[GL.iNet] glinet_gl-ar750s-nor (ath79/nand)",
    "target": "ath79/nand",
    "profile": "glinet_gl-ar750s-nor"
  },
  "glinet_gl_ar750s_nor_nand": {
    "name": "[GL.iNet] glinet_gl-ar750s-nor-nand (ath79/nand)",
    "target": "ath79/nand",
    "profile": "glinet_gl-ar750s-nor-nand"
  },
  "glinet_gl_e750": {
    "name": "[GL.iNet] glinet_gl-e750 (ath79/nand)",
    "target": "ath79/nand",
    "profile": "glinet_gl-e750"
  },
  "glinet_gl_s200_nor": {
    "name": "[GL.iNet] glinet_gl-s200-nor (ath79/nand)",
    "target": "ath79/nand",
    "profile": "glinet_gl-s200-nor"
  },
  "glinet_gl_s200_nor_nand": {
    "name": "[GL.iNet] glinet_gl-s200-nor-nand (ath79/nand)",
    "target": "ath79/nand",
    "profile": "glinet_gl-s200-nor-nand"
  },
  "glinet_gl_x1200_nor": {
    "name": "[GL.iNet] glinet_gl-x1200-nor (ath79/nand)",
    "target": "ath79/nand",
    "profile": "glinet_gl-x1200-nor"
  },
  "glinet_gl_x1200_nor_nand": {
    "name": "[GL.iNet] glinet_gl-x1200-nor-nand (ath79/nand)",
    "target": "ath79/nand",
    "profile": "glinet_gl-x1200-nor-nand"
  },
  "glinet_gl_xe300": {
    "name": "[GL.iNet] glinet_gl-xe300 (ath79/nand)",
    "target": "ath79/nand",
    "profile": "glinet_gl-xe300"
  },
  "asus_pl_ac56": {
    "name": "[華碩 ASUS] asus_pl-ac56 (ath79/generic)",
    "target": "ath79/generic",
    "profile": "asus_pl-ac56"
  },
  "asus_rp_ac51": {
    "name": "[華碩 ASUS] asus_rp-ac51 (ath79/generic)",
    "target": "ath79/generic",
    "profile": "asus_rp-ac51"
  },
  "asus_rp_ac66": {
    "name": "[華碩 ASUS] asus_rp-ac66 (ath79/generic)",
    "target": "ath79/generic",
    "profile": "asus_rp-ac66"
  },
  "asus_rt_ac59u": {
    "name": "[華碩 ASUS] asus_rt-ac59u (ath79/generic)",
    "target": "ath79/generic",
    "profile": "asus_rt-ac59u"
  },
  "asus_rt_ac59u_v2": {
    "name": "[華碩 ASUS] asus_rt-ac59u-v2 (ath79/generic)",
    "target": "ath79/generic",
    "profile": "asus_rt-ac59u-v2"
  },
  "asus_zenwifi_cd6n": {
    "name": "[華碩 ASUS] asus_zenwifi-cd6n (ath79/generic)",
    "target": "ath79/generic",
    "profile": "asus_zenwifi-cd6n"
  },
  "asus_zenwifi_cd6r": {
    "name": "[華碩 ASUS] asus_zenwifi-cd6r (ath79/generic)",
    "target": "ath79/generic",
    "profile": "asus_zenwifi-cd6r"
  },
  "glinet_6408": {
    "name": "[GL.iNet] glinet_6408 (ath79/generic)",
    "target": "ath79/generic",
    "profile": "glinet_6408"
  },
  "glinet_6416": {
    "name": "[GL.iNet] glinet_6416 (ath79/generic)",
    "target": "ath79/generic",
    "profile": "glinet_6416"
  },
  "glinet_gl_ar150": {
    "name": "[GL.iNet] glinet_gl-ar150 (ath79/generic)",
    "target": "ath79/generic",
    "profile": "glinet_gl-ar150"
  },
  "glinet_gl_ar300m_lite": {
    "name": "[GL.iNet] glinet_gl-ar300m-lite (ath79/generic)",
    "target": "ath79/generic",
    "profile": "glinet_gl-ar300m-lite"
  },
  "glinet_gl_ar300m16": {
    "name": "[GL.iNet] glinet_gl-ar300m16 (ath79/generic)",
    "target": "ath79/generic",
    "profile": "glinet_gl-ar300m16"
  },
  "glinet_gl_ar750": {
    "name": "[GL.iNet] glinet_gl-ar750 (ath79/generic)",
    "target": "ath79/generic",
    "profile": "glinet_gl-ar750"
  },
  "glinet_gl_mifi": {
    "name": "[GL.iNET] glinet_gl-mifi (ath79/generic)",
    "target": "ath79/generic",
    "profile": "glinet_gl-mifi"
  },
  "glinet_gl_usb150": {
    "name": "[GL.iNET] glinet_gl-usb150 (ath79/generic)",
    "target": "ath79/generic",
    "profile": "glinet_gl-usb150"
  },
  "glinet_gl_x300b": {
    "name": "[GL.iNet] glinet_gl-x300b (ath79/generic)",
    "target": "ath79/generic",
    "profile": "glinet_gl-x300b"
  },
  "glinet_gl_x750": {
    "name": "[GL.iNet] glinet_gl-x750 (ath79/generic)",
    "target": "ath79/generic",
    "profile": "glinet_gl-x750"
  },
  "qihoo_c301": {
    "name": "[360] qihoo_c301 (ath79/generic)",
    "target": "ath79/generic",
    "profile": "qihoo_c301"
  },
  "xiaomi_aiot_ac2350": {
    "name": "[小米] xiaomi_aiot-ac2350 (ath79/generic)",
    "target": "ath79/generic",
    "profile": "xiaomi_aiot-ac2350"
  },
  "xiaomi_mi_router_4q": {
    "name": "[小米] xiaomi_mi-router-4q (ath79/generic)",
    "target": "ath79/generic",
    "profile": "xiaomi_mi-router-4q"
  },
  "asus_rt_ac53u": {
    "name": "[華碩 ASUS] asus_rt-ac53u (bcm47xx/mips74k)",
    "target": "bcm47xx/mips74k",
    "profile": "asus_rt-ac53u"
  },
  "asus_rt_n14uhp": {
    "name": "[華碩 ASUS] asus_rt-n14uhp (bcm47xx/mips74k)",
    "target": "bcm47xx/mips74k",
    "profile": "asus_rt-n14uhp"
  },
  "asus_rt_n15u": {
    "name": "[華碩 ASUS] asus_rt-n15u (bcm47xx/mips74k)",
    "target": "bcm47xx/mips74k",
    "profile": "asus_rt-n15u"
  },
  "asus_rt_n16": {
    "name": "[華碩 ASUS] asus_rt-n16 (bcm47xx/mips74k)",
    "target": "bcm47xx/mips74k",
    "profile": "asus_rt-n16"
  },
  "asus_rt_n66u": {
    "name": "[華碩 ASUS] asus_rt-n66u (bcm47xx/mips74k)",
    "target": "bcm47xx/mips74k",
    "profile": "asus_rt-n66u"
  },
  "asus_rt_n66w": {
    "name": "[華碩 ASUS] asus_rt-n66w (bcm47xx/mips74k)",
    "target": "bcm47xx/mips74k",
    "profile": "asus_rt-n66w"
  },
  "asus_gt_ac5300": {
    "name": "[華碩 ASUS] asus_gt-ac5300 (bcm4908/generic)",
    "target": "bcm4908/generic",
    "profile": "asus_gt-ac5300"
  },
  "asus_rt_n56u": {
    "name": "[華碩 ASUS] asus_rt-n56u (ramips/rt3883)",
    "target": "ramips/rt3883",
    "profile": "asus_rt-n56u"
  }
}
````

## File: shell/sync-devices.py
````py
#!/usr/bin/env python3
"""
同步官方最新設備資料庫並自動注入中文化與設備註解，改寫 build-firmware.yml 選單
"""
import json
import re
import urllib.request
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent.parent
DEVICES_JSON_PATH = BASE_DIR / "data" / "devices.json"
WORKFLOW_PATH = BASE_DIR / ".github" / "workflows" / "build-firmware.yml"

# 1. 品牌英文 -> 繁體中文對照字典
VENDOR_ZH_MAP = {
    "x86": "x86",
    "FriendlyElec": "友善 NanoPi",
    "FriendlyARM": "友善 NanoPi",
    "Raspberry Pi": "樹莓派",
    "Xiaomi": "小米",
    "Redmi": "紅米",
    "GL.iNet": "GL.iNet",
    "ASUS": "華碩 ASUS",
    "TP-Link": "TP-Link",
    "Qihoo": "360",
    "360": "360",
    "JCG": "捷稀 JCG",
    "Phicomm": "斐訊",
    "H3C": "華三 H3C",
    "Bananapi": "香蕉派 Banana Pi",
    "Sinovoip": "香蕉派 Banana Pi",
    "Linksys": "領勢 Linksys",
    "Netgear": "網件 Netgear",
    "Mercusys": "水星",
    "ZTE": "中興 ZTE",
}

# 2. 熱門知名設備之精準中文詳細備註
KNOWN_DESCRIPTIONS = {
    "x86_generic": "[x86] 標準軟路由 / 工控機 (N100, J4125) / 虛擬機 (PVE, ESXi, PC)",
    "x86_legacy": "[x86] 傳統 BIOS 引導舊主機 (Legacy MBR)",
    "friendlyarm_nanopi-r2s": "[友善] NanoPi R2S (雙千兆經典軟路由)",
    "friendlyarm_nanopi-r2c": "[友善] NanoPi R2C (雙千兆軟路由)",
    "friendlyarm_nanopi-r4s": "[友善] NanoPi R4S (RK3399 高效軟路由)",
    "friendlyarm_nanopi-r4se": "[友善] NanoPi R4SE (內建 eMMC 高效軟路由)",
    "friendlyarm_nanopi-r5s": "[友善] NanoPi R5S (三網口 雙 2.5G 軟路由)",
    "friendlyarm_nanopi-r5c": "[友善] NanoPi R5C (雙 2.5G 迷你軟路由)",
    "friendlyarm_nanopi-r6s": "[友善] NanoPi R6S (RK3588 雙 2.5G 旗艦軟路由)",
    "friendlyarm_nanopi-r6c": "[友善] NanoPi R6C (RK3588 旗艦軟路由)",
    "rpi-4": "[樹莓派] Raspberry Pi 4 Model B / CM4",
    "rpi-5": "[樹莓派] Raspberry Pi 5 (新一代高效單板電腦)",
    "rpi-3": "[樹莓派] Raspberry Pi 3 Model B / B+",
    "xiaomi_redmi-router-ax6000": "[紅米] Redmi AX6000 (MT7986 旗艦家用路由)",
    "xiaomi_mi-router-ax3000t": "[小米] 小米路由器 AX3000T (高 CP 值 Wi-Fi 6)",
    "xiaomi_mi-router-wr30u": "[小米] 小米路由器 WR30U (一般版 / 電信運營商版)",
    "xiaomi_redmi-router-ax3200": "[紅米] Redmi AX3200 / 小米 AX6S",
    "xiaomi_mi-router-4a-gigabit": "[小米] 小米路由器 4A 千兆版 (MT7621)",
    "glinet_gl-mt3000": "[GL.iNet] GL-MT3000 (Beryl AX 便攜旅行路由)",
    "glinet_gl-mt6000": "[GL.iNet] GL-MT6000 (Flint 2 雙 2.5G 旗艦路由)",
    "glinet_gl-mt2500": "[GL.iNet] GL-MT2500 / MT2500A (Brume 2 雙網口網關)",
    "glinet_gl-axt1800": "[GL.iNet] GL-AXT1800 (Slate AX 三頻旅行路由)",
    "glinet_gl-ax1800": "[GL.iNet] GL-AX1800 (Flint 雙頻 Wi-Fi 6 路由)",
    "asus_tuf-gaming-ax4200": "[華碩] ASUS TUF Gaming AX4200 電競路由器",
    "tplink_tl-xdr6088": "[TP-Link] TL-XDR6088 (雙 2.5G 旗艦 Wi-Fi 6)",
    "qihoo_360-t7": "[360] 360 T7 (聯發科高性價比神機)",
    "jcg_q30-pro": "[捷稀] JCG Q30 Pro (MT7981 Wi-Fi 6)",
    "phicomm_k2p": "[斐訊] Phicomm K2P (MT7621 經典千兆神機)",
}

def format_chinese_name(pid, vendor, title, target):
    """將設備名稱與品牌轉換為優雅的中文描述格式"""
    # 1. 優先使用手動精心設定的中文解釋
    if pid in KNOWN_DESCRIPTIONS:
        return KNOWN_DESCRIPTIONS[pid]

    # 2. 自動中文化品牌名稱
    vendor_zh = VENDOR_ZH_MAP.get(vendor, vendor)
    
    # 清理標題重複包含品牌名稱的問題 (例: Xiaomi Xiaomi Router -> 路由器)
    clean_title = title
    for v in [vendor, vendor_zh]:
        clean_title = re.sub(rf"^{v}\s+", "", clean_title, flags=re.IGNORECASE)

    return f"[{vendor_zh}] {clean_title} ({target})"

def load_local_devices():
    if DEVICES_JSON_PATH.exists():
        with open(DEVICES_JSON_PATH, "r", encoding="utf-8") as f:
            return json.load(f)
    return {}

def fetch_upstream_devices():
    urls = [
        "https://downloads.immortalwrt.org/releases/24.10.0/.overview.json",
        "https://downloads.openwrt.org/releases/24.10.0/.overview.json"
    ]
    found_profiles = {}
    for url in urls:
        try:
            req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
            with urllib.request.urlopen(req, timeout=10) as resp:
                data = json.loads(resp.read().decode("utf-8"))
                for item in data.get("profiles", []):
                    pid = item.get("id")
                    target = item.get("target")
                    titles = item.get("titles", [])
                    title_str = titles[0].get("title", pid) if titles else pid
                    vendor_str = titles[0].get("vendor", "") if titles else ""
                    if pid and target:
                        found_profiles[pid] = {
                            "vendor": vendor_str,
                            "title": title_str,
                            "target": target
                        }
        except Exception as e:
            print(f"嘗試抓取 {url} 略過: {e}")
    return found_profiles

def main():
    print("正在讀取本地設備庫...")
    devices = load_local_devices()

    upstream = fetch_upstream_devices()
    print(f"掃描官方資料庫完畢，發現 {len(upstream)} 款設備規格。")

    # 自動中文化並收錄熱門品牌
    for pid, info in upstream.items():
        vendor_lower = info["vendor"].lower()
        if any(brand in vendor_lower for brand in ["xiaomi", "redmi", "gl.inet", "friendlyarm", "raspberry", "asus", "tplink", "qihoo"]):
            slug = pid.replace("-", "_").lower()
            name_zh = format_chinese_name(pid, info["vendor"], info["title"], info["target"])
            devices[slug] = {
                "name": name_zh,
                "target": info["target"],
                "profile": pid
            }

    # 確保基本 x86 條目始終存在
    if "x86_generic" not in devices:
        devices["x86_generic"] = {
            "name": KNOWN_DESCRIPTIONS["x86_generic"],
            "target": "x86/64",
            "profile": "generic"
        }
    if "x86_legacy" not in devices:
        devices["x86_legacy"] = {
            "name": KNOWN_DESCRIPTIONS["x86_legacy"],
            "target": "x86/64",
            "profile": "legacy"
        }

    # 寫入 data/devices.json
    DEVICES_JSON_PATH.parent.mkdir(parents=True, exist_ok=True)
    with open(DEVICES_JSON_PATH, "w", encoding="utf-8") as f:
        json.dump(devices, f, ensure_ascii=False, indent=2)
    print("✓ data/devices.json 已完成全設備中文標註與更新。")

    # 自動改寫 build-firmware.yml 下拉選單
    if WORKFLOW_PATH.exists():
        yaml_options = []
        for key, data in devices.items():
            yaml_options.append(f"          - '{key}: {data['name']}'")
        options_str = "\n".join(yaml_options)

        with open(WORKFLOW_PATH, "r", encoding="utf-8") as f:
            content = f.read()

        pattern = r"(# --- AUTO_DEVICES_START ---)(.*?)(# --- AUTO_DEVICES_END ---)"
        replacement = f"\\1\n{options_str}\n          \\3"
        new_content = re.sub(pattern, replacement, content, flags=re.DOTALL)

        with open(WORKFLOW_PATH, "w", encoding="utf-8") as f:
            f.write(new_content)

        print("✓ build-firmware.yml 下拉選單已注入中文註解選項！")

if __name__ == "__main__":
    main()

````

## File: shell/custom-packages.sh
````sh
#!/usr/bin/env bash
# ==============================================================================
# 自訂擴充軟體包選單 (預載官方英文 Web + Argon 主題與 Argon-Config 設定後台)
# ==============================================================================

CUSTOM_PACKAGES=""

# ==============================================================================
# 0. 核心基礎套件 (預設一同安裝)
# ==============================================================================
# 核心 Web 網頁介面 (原生官方英文)
CUSTOM_PACKAGES="$CUSTOM_PACKAGES luci"

# Argon 現代自適應主題 + Argon 外觀配置外掛 (兩者一同預裝)
CUSTOM_PACKAGES="$CUSTOM_PACKAGES luci-theme-argon luci-app-argon-config"

# 旁路由通用底層工具鏈 (預先植入)
CUSTOM_PACKAGES="$CUSTOM_PACKAGES kmod-tun ca-bundle curl tar coreutils-nohup bash"

# ==============================================================================
# 1. 介面語言包 (選用，需要中文時取消註解即可)
# ==============================================================================
# 繁體中文語言包 (台灣 / 香港)
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES luci-i18n-base-zh-tw"

# ==============================================================================
# 3. 其他代理客戶端 (選用)
# ==============================================================================
# OpenClash (Clash.Meta / Mihomo 內核代理客戶端)
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES luci-app-openclash"

# PassWall (經典代理工具 + 常用組件)
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES luci-app-passwall"

# HomeProxy (ImmortalWrt 官方主推)
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES luci-app-homeproxy"

# Mihomo
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES luci-app-mihomo"

# v2rayA
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES v2raya xray-core luci-app-v2raya"

# ==============================================================================
# 4. DNS 防污染與廣告過濾 (選用)
# ==============================================================================
# SmartDNS
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES smartdns luci-app-smartdns"

# MosDNS
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES mosdns luci-app-mosdns"

# AdGuard Home
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES adguardhome luci-app-adguardhome"

# Adblock (官方原生廣告過濾)
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES adblock luci-app-adblock"

# ==============================================================================
# 5. 異地組網、內網穿透與 VPN (選用)
# ==============================================================================
# Tailscale
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES tailscale iptables-nft luci-app-tailscale"

# ZeroTier
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES zerotier luci-app-zerotier"

# WireGuard
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES kmod-wireguard wireguard-tools luci-app-wireguard"

# FRP Client
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES frpc luci-app-frpc"

# ==============================================================================
# 6. 常用網路功能、系統工具與維護 (選用)
# ==============================================================================
# ttyd 終端機
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES ttyd luci-app-ttyd"

# 定時自動重啟
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES luci-app-autoreboot"

# UPnP 自動通訊埠對應
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES miniupnpd luci-app-upnp"

# WOL 網路喚醒
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES etherwake luci-app-wol"

# Diskman 磁碟管理
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES e2fsprogs fdisk smartmontools luci-app-diskman"

# Samba 4 局域網檔案共享
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES samba4-server luci-app-samba4"

# 常用命令列除錯測速工具箱
# CUSTOM_PACKAGES="$CUSTOM_PACKAGES wget-ssl htop lsblk iperf3"

export CUSTOM_PACKAGES

````

## File: shell/fetch-versions.sh
````sh
#!/usr/bin/env bash
# ==============================================================================
# 腳本名稱: fetch-versions.sh
# 功能描述: 自動讀取官方 OpenWrt 或 ImmortalWrt 的版本清單與最新正式發布版本
# ==============================================================================
set -euo pipefail

TARGET_TYPE="${1:-ImmortalWrt}"
ACTION="${2:-list}" # 支援 list 或 latest

case "${TARGET_TYPE,,}" in
  openwrt)
    REPO_URL="https://github.com/openwrt/openwrt.git"
    ;;
  immortalwrt)
    REPO_URL="https://github.com/immortalwrt/immortalwrt.git"
    ;;
  *)
    echo "錯誤: 未知的韌體類型 '$TARGET_TYPE'，請指定 openwrt 或 immortalwrt。" >&2
    exit 1
    ;;
esac

# 透過 git ls-remote 即時查詢遠端 tags，免除 GitHub API 訪問頻率限制
RAW_TAGS=$(git ls-remote --tags --refs "$REPO_URL" "v[0-9]*" 2>/dev/null \
  | awk -F'/' '{print $3}' \
  | sed 's/^v//' \
  | grep -E '^[0-9]+\.[0-9]+(\.[0-9]+)?$' \
  | sort -V -r | uniq)

# 當網路異常時的安全降級預設版本列表
if [ -z "$RAW_TAGS" ]; then
  if [[ "${TARGET_TYPE,,}" == "openwrt" ]]; then
    RAW_TAGS=$(printf "24.10.0\n23.05.5\n23.05.4\n23.05.3\n23.05.2")
  else
    RAW_TAGS=$(printf "24.10.0\n23.05.4\n23.05.3\n23.05.2\n21.02.7")
  fi
fi

if [ "$ACTION" = "latest" ]; then
  echo "$RAW_TAGS" | head -n 1
else
  echo "$RAW_TAGS"
fi

````

## File: README.md
````md
# 🚀 OpenWrt & ImmortalWrt 雙核心雲端自訂韌體構建工具

基於 **GitHub Actions CI** 的現代化雲端 ImageBuilder 自動化構建系統。無需繁複的本地交叉編譯環境，在 **3 ~ 5 分鐘** 內即可快速封裝產出專屬的軟路由與虛擬機韌體。

---

### ✨ 核心功能亮點

* 🔄 **雙系統自由切換**：下拉選單自由選擇構建 **OpenWrt** 官方原版或 **ImmortalWrt** 衍生版。
* 🔍 **智慧自動抓取版本**：版本欄位預設為 `auto`，自動動態查詢上游官方倉庫的最新正式穩定版（支援 25.12+ `apk` 與 24.10/23.05 `opkg` 架構）。
* 💾 **自訂磁碟分區容量（單位：GB）**：直接輸入數字（如 `1`、`2`、`4`），底層自動精確換算為 MB（`GB * 1024`）擴展 Rootfs 空間。
* 📱 **全設備預設選單 & 支援自動更新**：
  * 預載全系列主流設備（x86_64、友善 NanoPi 全系列、樹莓派、紅米 AX6000、GL.iNet 全系列、ASUS、TP-Link 等），自動綁定 Target 與 Profile。
  * 具備 `sync-upstream.yml` 定時任務，每週自動同步官方最新支援硬體並更新選單。
* 🛡️ **開箱即用旁路由模式（Bypass Router / 二級網關）**：
  * 一鍵勾選啟用旁路由專用模式，引導輸入本機 IP、主路由網關與自訂 DNS。
  * 首次開機自動**關閉旁路由 DHCP**、**關閉 IPv6 廣播**、**禁用獨立 WAN 避免路由衝突**。
  * 自動配置 LAN 區域 **NAT 動態偽裝（Masquerade）**，徹底解決 iPhone / 蘋果設備常見的三角非對稱路由丟包問題！
* 🎨 **Argon 現代主題雙件套（預設預裝）**：
  * 預裝 `luci-theme-argon` 現代自適應主題。
  * 預裝 `luci-app-argon-config` 外觀配置面板，登入後進入「System -> Argon Config」即可自訂高清背景桌布、切換毛玻璃半透明效果。
* 📦 **官方原廠軟體源一鍵切換**：
  * 可選開關 `use_official_repo`，自動將 ImmortalWrt 預設夾帶的 `vsean` 等第三方鏡像無縫替換為官方正版 `downloads.immortalwrt.org`。
* 🖥️ **全虛擬化格式支援**：
  * 除了標準的實體刷機包 `.img.gz`，系統自動轉換生成 VMware 專用的 **動態配置 `.vmdk` 虛擬磁碟**（可直接掛載至 ESXi / Workstation / PVE）。
  * 同步產出 Hyper-V `.vhdx` 與安裝引導 `.iso` 鏡像檔。
* 🛡️ **智慧相依自癒打包（Self-Healing）**：
  * 打包時若遇到官方源缺少特定套件，編譯器會自動捕獲缺失組件與父級依賴，自動剔除衝突套件後原地重新封裝，保證 100% 構建成功不中斷。

---

### 🚀 快速上手指南

1. **Fork 本儲存庫** 到您個人的 GitHub 帳號。
2. 進入儲存庫頁面，點選頂部的 **Actions** 標籤。
3. 在左側清單點選 **「構建 OpenWrt / ImmortalWrt 自訂韌體」**。
4. 點擊右側的 **Run workflow**，填寫您的自訂偏好：

| 參數欄位 | 說明 | 預設值 | 推薦範例 |
| :--- | :--- | :---: | :--- |
| **韌體系統分支** | 選擇 `ImmortalWrt` 或 `OpenWrt` | `ImmortalWrt` | 推薦 `ImmortalWrt`（功能最全） |
| **韌體版本** | 填寫 `auto` 自動抓取最新版，亦可指定版本 | `auto` | `auto`、`25.12.2`、`24.10.0` |
| **軟體包分區空間** | 根分區磁碟空間大小（單位：GB） | `1` | `1`、`2`、`4` |
| **設備型號** | 直接從下拉選單選擇你的路由器或軟路由型號 | `x86_generic` | 標準工控機、N100、J4125 選預設 |
| **改為官方原廠源** | 是否強制將預設鏡像替換為官方 downloads 源 | `false` | 想確保純官方源可勾選 `true` |
| **旁路由開關** | 是否作為旁路由 / 二級網關（關閉 DHCP/開啟 NAT） | `false` | 作為旁路由時請務必勾選 `true` |
| **本機 LAN IP** | 本設備的管理 IP 位址 | `192.168.100.1` | 旁路由請填同網段如 `192.168.100.1` |
| **主路由網關** | 【旁路由專用】主路由器的 IP 位址 | `192.168.100.2` | 填寫你主路由的 IP（如 `192.168.86.1`） |
| **自訂 DNS** | 【旁路由專用】自訂 DNS 解析伺服器 | `192.168.100.2 8.8.8.8` | 多個 DNS 請用空格分開 |
| **整合 Docker** | 是否預裝 Docker 引擎與 Dockerman 視覺化介面 | `false` | 軟路由用戶可按需勾選 |
| **PPPoE 撥號** | 【主路由專用】是否預設啟用 WAN 口寬頻撥號 | `false` | 旁路由請保持 `false` |

5. 點擊綠色按鈕 **Run workflow** 開始構建。約 3~5 分鐘後，編譯完成的檔案會自動發布至倉庫首頁的 **Releases** 永久保存！

---

### 🌐 旁路由（二級網關）網路拓撲推薦配置

當你啟用了 **旁路由模式（`is_bypass_router = true`）** 時：

```text
       [ 光貓 / 小烏龜 ]
              │
       [ 主路由器 (例如: 192.168.86.1) ] ── (開啟 DHCP / 發放 Wi-Fi)
              │
              ├── [ 旁路由 (例如: 192.168.86.111) ]  <-- 運行 DAED / 代理外掛
              │         網關指向: 192.168.86.1
              │         DNS 指向: 192.168.86.1
              │         DHCP: 已關閉 (防止局域網衝突)
              │
              └── [ 電腦 / 手機 / 智慧電視 ]
                        想要翻牆/去廣告的設備：網關手動填寫 192.168.86.111
                        普通家用設備：網關保持預設 192.168.86.1 直連
```

---

### 📦 自訂額外外掛與代理工具

倉庫中的 `shell/custom-packages.sh` 已經預先整理好最常見的外掛選單。
若需要預裝某個特定插件，**只需編輯該檔案，刪除該行最前面的「#」號**解除註解即可：

* **代理客戶端**：`HomeProxy`（sing-box）、`OpenClash`（Mihomo）、`PassWall`、`v2rayA` 等。
* **DNS 與廣告過濾**：`SmartDNS`、`MosDNS`、`AdGuard Home`、`Adblock` 等。
* **組網穿透**：`Tailscale`、`ZeroTier`、`WireGuard`、`FRP Client` 等。
* **系統與 NAS 工具**：`ttyd 終端機`、`定時重啟`、`Samba 4`、`Diskman 磁碟管理`、`Aria2`、`qBittorrent` 等。

#### 🔍 官方外掛名稱線上檢索庫
在添加新外掛前，可至下列官方資料庫確認正確名稱：
* [OpenWrt 官方全套件即時檢索庫 (Package Table)](https://openwrt.org/packages/table/start)
* [OpenWrt 官方韌體選擇器 (Firmware Selector)](https://firmware-selector.openwrt.org/)
* [ImmortalWrt 官方韌體選擇器 (含特色插件檢索)](https://firmware-selector.immortalwrt.org/)

---

### 🔑 首次開機預設認證資訊

固件刷入完成並首次開機後：

* **Web 管理後台網址**：`http://你設定的LAN_IP`（例如 `http://192.168.100.1` 或 `http://192.168.86.111`）
* **登入使用者名稱 (User)**：`root`
* **登入密碼 (Password)**：**無密碼（密碼欄留空，直接點擊「Login / 登入」即可）**
* **SSH 終端連線**：`ssh root@你設定的LAN_IP`（無密碼直接按 Enter）

---

### 📂 專案檔案結構導覽

```text
.
├── .github/
│   └── workflows/
│       ├── build-firmware.yml      # 主構建流程 (支援雙系統、旁路由模式、iStoreOS 首頁、發布 Release)
│       └── sync-upstream.yml       # 自動化任務 (定期同步官方最新版本號與設備庫)
├── data/
│   └── devices.json                # 支援設備資料庫 (SSOT 單一事實來源，含完整中文硬體註解)
├── files/
│   └── etc/
│       └── uci-defaults/
│           └── 99-custom.sh        # 首次開機自訂腳本 (自動配置旁路由、固定 IP、網關、QuickStart 跳轉)
├── shell/
│   ├── custom-packages.sh          # 自訂擴充軟體包選單 (精簡原生英文，含全功能註解)
│   ├── fetch-versions.sh           # 遠端即時版本偵測程式 (支援 auto/latest 動態抓取)
│   └── sync-devices.py             # 智慧設備中文化與自動注入更新腳本
├── build.sh                        # 核心構建主程式 (GB換算、下載ImageBuilder、自動轉換VMDK、容錯自癒)
└── README.md                       # 專案繁體中文使用說明文件
```

---

### 🔒 安全性聲明（關於 PPPoE 撥號）
* 在 GitHub Actions 構建過程中，**系統絕不會在 Releases 頁面或公開日誌中輸出您的 PPPoE 帳號與密碼**。
* **⚠️ 安全提醒**：若您的 GitHub 儲存庫為 **公開（Public）倉庫**，任何人都可下載您的 Release 韌體並解壓讀取底層設定檔。因此**在公開倉庫構建時，強烈建議將 PPPoE 保持關閉留空**，待刷機完成後進入本地後台再行輸入！

````

## File: build.sh
````sh
#!/usr/bin/env bash
# ==============================================================================
# 核心構建程式: build.sh
# 支援 Argon 主題 + Argon-Config 同步打包預裝 + 旁路由模式 + VMware .vmdk
# ==============================================================================
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

FW_TYPE="${FIRMWARE_TYPE:-ImmortalWrt}"
FW_VER="${VERSION:-25.12.6}"
SELECTED_DEVICE="${DEVICE_MODEL:-x86_generic}"
SIZE_IN_GB="${ROOTFS_SIZE_G:-1}"
DOCKER_FLAG="${INCLUDE_DOCKER:-false}"
USE_OFFICIAL="${USE_OFFICIAL_REPO:-false}"
IS_BYPASS="${IS_BYPASS_ROUTER:-false}"
TARGET_IP="${LAN_IP:-192.168.100.1}"
GW_IP="${GATEWAY_IP:-192.168.100.2}"
DNS_IPS="${DNS_SERVERS:-192.168.100.2 8.8.8.8}"
PPPOE_EN="${ENABLE_PPPOE:-false}"

# 1. 解析設備鍵名
DEVICE_KEY=$(echo "$SELECTED_DEVICE" | cut -d':' -f1 | tr -d ' ')
DEVICES_FILE="$ROOT_DIR/data/devices.json"

TARGET_INPUT=""
PROFILE_NAME=""

if [ -f "$DEVICES_FILE" ]; then
  TARGET_INPUT=$(jq -r --arg k "$DEVICE_KEY" '.[$k].target // empty' "$DEVICES_FILE")
  PROFILE_NAME=$(jq -r --arg k "$DEVICE_KEY" '.[$k].profile // empty' "$DEVICES_FILE")
fi

if [ -z "$TARGET_INPUT" ] || [ -z "$PROFILE_NAME" ]; then
  echo "警告: 在 devices.json 未能找到 '$DEVICE_KEY'，預設回退至 x86/64 generic"
  TARGET_INPUT="x86/64"
  PROFILE_NAME="generic"
fi

echo "=========================================================="
echo "  開始構建雲端自訂韌體"
echo "  系統類型: $FW_TYPE"
echo "  系統版本: $FW_VER"
echo "  所選設備: $DEVICE_KEY"
echo "  目標架構 (Target): $TARGET_INPUT"
echo "  設備代號 (Profile): $PROFILE_NAME"
echo "  官方原廠源: $([ "$USE_OFFICIAL" = "true" ] && echo "啟用" || echo "停用")"
echo "  網路模式: $([ "$IS_BYPASS" = "true" ] && echo "🛡️ 旁路由模式" || echo "🌐 主路由模式")"
echo "  本機 LAN IP: $TARGET_IP"
if [ "$IS_BYPASS" = "true" ]; then
  echo "  主路由網關: $GW_IP"
  echo "  自訂 DNS: $DNS_IPS"
fi
echo "  設定容量: $SIZE_IN_GB GB"
echo "=========================================================="

# 2. 驗證容量並換算為 MB
if ! [[ "$SIZE_IN_GB" =~ ^[0-9]+(\.[0-9]+)?$ ]]; then
  echo "錯誤: 輸入的空間大小必須為數字！當前值: '$SIZE_IN_GB'" >&2
  exit 1
fi
PARTSIZE_MB=$(awk -v gb="$SIZE_IN_GB" 'BEGIN { printf "%.0f", gb * 1024 }')
echo "✓ 軟體包分區已轉換: ${SIZE_IN_GB} GB -> ${PARTSIZE_MB} MB"

IFS='/' read -r TARGET_DIR SUBTARGET_DIR <<< "$TARGET_INPUT"

# 3. 下載官方 ImageBuilder
if [[ "${FW_TYPE,,}" == "openwrt" ]]; then
  BASE_URL="https://downloads.openwrt.org/releases/${FW_VER}/targets/${TARGET_DIR}/${SUBTARGET_DIR}"
  ARCHIVE_NAME="openwrt-imagebuilder-${FW_VER}-${TARGET_DIR}-${SUBTARGET_DIR}.Linux-x86_64.tar.zst"
else
  BASE_URL="https://downloads.immortalwrt.org/releases/${FW_VER}/targets/${TARGET_DIR}/${SUBTARGET_DIR}"
  ARCHIVE_NAME="immortalwrt-imagebuilder-${FW_VER}-${TARGET_DIR}-${SUBTARGET_DIR}.Linux-x86_64.tar.zst"
fi

WORKDIR="$ROOT_DIR/build_workspace"
OUTPUT_DIR="$ROOT_DIR/output"
mkdir -p "$WORKDIR" "$OUTPUT_DIR"

echo "下載官方 ImageBuilder: $BASE_URL/$ARCHIVE_NAME"
if ! wget -q -c --timeout=30 --tries=3 "$BASE_URL/$ARCHIVE_NAME" -O "$WORKDIR/$ARCHIVE_NAME"; then
  ARCHIVE_NAME="${ARCHIVE_NAME%.zst}.xz"
  echo "嘗試 .tar.xz 備用格式: $BASE_URL/$ARCHIVE_NAME"
  wget -c --timeout=30 --tries=3 "$BASE_URL/$ARCHIVE_NAME" -O "$WORKDIR/$ARCHIVE_NAME"
fi

echo "正在解壓縮 ImageBuilder..."
tar -xf "$WORKDIR/$ARCHIVE_NAME" -C "$WORKDIR"
EXTRACTED_DIR=$(find "$WORKDIR" -maxdepth 1 -type d -name "*imagebuilder*" | head -n 1)
cd "$EXTRACTED_DIR"

# 4. 讀取並整合軟體包清單
source "$ROOT_DIR/shell/custom-packages.sh"
PACKAGES_TO_BUILD="$CUSTOM_PACKAGES"

if [[ "$DOCKER_FLAG" == "true" ]]; then
  echo "✓ 已勾選整合 Docker 與 Dockerman 管理套件"
  PACKAGES_TO_BUILD="$PACKAGES_TO_BUILD docker dockerd docker-compose luci-app-dockerman"
fi

is_apk=false
if [[ "$FW_VER" =~ ^25\. ]] || [ -f "staging_dir/host/bin/apk" ]; then
  is_apk=true
  PACKAGES_TO_BUILD=$(echo "$PACKAGES_TO_BUILD" | sed 's/luci-i18n-opkg-zh-tw//g; s/luci-app-opkg//g')
fi

# 5. 整合 Overlay 檔案 (files 系統覆蓋層)
mkdir -p files/etc/uci-defaults files/etc/config
cp -r "$ROOT_DIR/files/"* files/

cat <<EOF > files/etc/custom_network_config
CUSTOM_LAN_IP="$TARGET_IP"
IS_BYPASS_ROUTER="$IS_BYPASS"
GATEWAY_IP="$GW_IP"
DNS_SERVERS="$DNS_IPS"
USE_OFFICIAL_REPO="$USE_OFFICIAL"
FW_SYSTEM_TYPE="$FW_TYPE"
ENABLE_ISTOREOS_HOME="false"
EOF

if [[ "$PPPOE_EN" == "true" ]]; then
  cat <<EOF > files/etc/config/pppoe-settings
ENABLE_PPPOE="yes"
PPPOE_ACCOUNT="${PPPOE_ACCOUNT:-}"
PPPOE_PASSWORD="${PPPOE_PASSWORD:-}"
EOF
fi

# 6. 【精確下載】Argon 主題與 Argon-Config 實體套件至 packages/ 目錄
mkdir -p packages

if [[ " $PACKAGES_TO_BUILD " =~ " luci-theme-argon " ]] || [[ " $PACKAGES_TO_BUILD " =~ " luci-app-argon-config " ]]; then
  echo ""
  echo "=========================================================="
  echo "  正在下載 luci-theme-argon 與 luci-app-argon-config..."
  echo "=========================================================="

  ARGON_API="https://api.github.com/repos/jerrykuku/luci-theme-argon/releases/latest"
  ARGON_JSON=$(curl -sL --connect-timeout 15 "$ARGON_API" 2>/dev/null || true)

  if [ "$is_apk" = true ]; then
    THEME_URL=$(echo "$ARGON_JSON" | grep -oE 'https://github.com/jerrykuku/luci-theme-argon/releases/download/[^"]+luci-theme-argon[^"]*\.apk' | head -n1 || true)
    CONFIG_URL=$(echo "$ARGON_JSON" | grep -oE 'https://github.com/jerrykuku/luci-theme-argon/releases/download/[^"]+luci-app-argon-config[^"]*\.apk' | head -n1 || true)

    # 官方 Release 備援直鏈 (v3.1.1 完整收錄兩者 APK)
    [ -z "$THEME_URL" ] && THEME_URL="https://github.com/jerrykuku/luci-theme-argon/releases/download/v3.1.1/luci-theme-argon-3.1.1-r1.apk"
    [ -z "$CONFIG_URL" ] && CONFIG_URL="https://github.com/jerrykuku/luci-theme-argon/releases/download/v3.1.1/luci-app-argon-config-3.1.1-r1.apk"
  else
    THEME_URL=$(echo "$ARGON_JSON" | grep -oE 'https://github.com/jerrykuku/luci-theme-argon/releases/download/[^"]+luci-theme-argon[^"]*\.ipk' | head -n1 || true)
    CONFIG_URL=$(echo "$ARGON_JSON" | grep -oE 'https://github.com/jerrykuku/luci-theme-argon/releases/download/[^"]+luci-app-argon-config[^"]*\.ipk' | head -n1 || true)

    [ -z "$THEME_URL" ] && THEME_URL="https://github.com/jerrykuku/luci-theme-argon/releases/download/v3.1.1/luci-theme-argon_3.1.1_all.ipk"
    [ -z "$CONFIG_URL" ] && CONFIG_URL="https://github.com/jerrykuku/luci-theme-argon/releases/download/v3.1.1/luci-app-argon-config_3.1.1_all.ipk"
  fi

  for pkg_url in "$THEME_URL" "$CONFIG_URL"; do
    [ -n "$pkg_url" ] || continue
    echo "下載: $(basename "$pkg_url")..."
    wget -q -c --timeout=25 --tries=3 "$pkg_url" -P packages/ || true
  done

  echo "✓ 本地 packages/ 倉庫確認:"
  ls -lh packages/ | grep -E "argon" || true
  echo "=========================================================="
  echo ""
fi

# 7. 清洗官方原廠源 (若開啟)
if [ "$USE_OFFICIAL" = "true" ]; then
  echo "正在將 ImageBuilder 編譯環境替換為官方源..."
  for repo_cfg in "repositories" "repositories.conf"; do
    if [ -f "$repo_cfg" ]; then
      if [[ "${FW_TYPE,,}" == "immortalwrt" ]]; then
        sed -i 's|mirrors.vsean.net/openwrt|downloads.immortalwrt.org|g' "$repo_cfg"
        sed -i 's|https://.*/releases/|https://downloads.immortalwrt.org/releases/|g' "$repo_cfg"
        sed -i 's|http://.*/releases/|https://downloads.immortalwrt.org/releases/|g' "$repo_cfg"
      else
        sed -i 's|https://.*/releases/|https://downloads.openwrt.org/releases/|g' "$repo_cfg"
        sed -i 's|http://.*/releases/|https://downloads.openwrt.org/releases/|g' "$repo_cfg"
      fi
    fi
  done
fi

if [[ "${FW_TYPE,,}" == "openwrt" ]]; then
  PACKAGES_TO_BUILD=$(echo "$PACKAGES_TO_BUILD" | sed 's/luci-app-turboacc//g')
fi

PACKAGES_TO_BUILD=$(echo "$PACKAGES_TO_BUILD" | xargs)
echo "最終交給套件管理器的軟體包列表: $PACKAGES_TO_BUILD"

# 8. 打包構建 (帶有容錯自癒)
execute_make_image() {
  local current_pkgs="$1"
  local log_tmp="/tmp/imagebuilder_build.log"

  echo "開始編譯產生固件映像檔..."
  if make image \
    PROFILE="$PROFILE_NAME" \
    PACKAGES="$current_pkgs" \
    FILES="files" \
    ROOTFS_PARTSIZE="$PARTSIZE_MB" \
    BIN_DIR="$OUTPUT_DIR" 2>&1 | tee "$log_tmp"; then
    
    echo "$current_pkgs" | tr ' ' '\n' | sort -u | grep -v '^$' > "$OUTPUT_DIR/custom_packages.txt"
    return 0
  fi

  local missing_pkgs=$(grep -E '^\s+[a-zA-Z0-9_\.\-\@]+ \(no such package\):' "$log_tmp" | awk '{print $1}' | tr '\n' ' ')
  local tag_missing=$(grep -oE "dependency '[^']+'" "$log_tmp" | cut -d"'" -f2 | tr '\n' ' ')
  local parent_raw=$(grep -oE '[a-zA-Z0-9_\.\-\@]+\[[^]]+\]' "$log_tmp" | cut -d'[' -f1 | grep -v '^world$' | tr '\n' ' ')
  local parent_clean=""
  for p in $parent_raw; do
    c_name=$(echo "$p" | sed -E 's/-[0-9].*//; s/_[0-9].*//')
    parent_clean="$parent_clean $c_name"
  done

  local missing_opkg=$(grep -oE "Unknown package '[^']+'" "$log_tmp" | cut -d"'" -f2 | tr '\n' ' ')
  local missing_opkg2=$(grep -oE "Cannot install package [^.]+" "$log_tmp" | awk '{print $NF}' | tr '\n' ' ')

  local all_culprits=$(echo "$missing_pkgs $tag_missing $parent_clean $missing_opkg $missing_opkg2" | xargs -n1 2>/dev/null | sed -E 's/@[a-zA-Z0-9_-]+//g' | grep -v '^make$' | sort -u | xargs 2>/dev/null || echo "")

  if [ -n "$all_culprits" ]; then
    echo "⚠️ 剔除不可用套件: $all_culprits 並重試..."
    local cleaned_pkgs="$current_pkgs"
    for item in $all_culprits; do
      cleaned_pkgs=$(echo "$cleaned_pkgs" | sed -E "s/(^| )$item(@[a-zA-Z0-9_-]+)?( |\$)/ /g")
      rm -f packages/*"$item"* 2>/dev/null || true
    done
    cleaned_pkgs=$(echo "$cleaned_pkgs" | xargs)

    if make image \
      PROFILE="$PROFILE_NAME" \
      PACKAGES="$cleaned_pkgs" \
      FILES="files" \
      ROOTFS_PARTSIZE="$PARTSIZE_MB" \
      BIN_DIR="$OUTPUT_DIR"; then
      echo "$cleaned_pkgs" | tr ' ' '\n' | sort -u | grep -v '^$' > "$OUTPUT_DIR/custom_packages.txt"
      return 0
    fi
    return 1
  fi

  return 1
}

execute_make_image "$PACKAGES_TO_BUILD"

# 9. 自動轉換 VMware .vmdk 虛擬磁碟格式
if ls "$OUTPUT_DIR"/*combined* 1> /dev/null 2>&1; then
  echo "正在生成 VMware .vmdk 虛擬磁碟..."
  for img_gz in "$OUTPUT_DIR"/*combined*.img.gz; do
    [ -f "$img_gz" ] || continue
    base_name=$(basename "$img_gz" .img.gz)
    raw_tmp="/tmp/${base_name}.img"
    vmdk_target="$OUTPUT_DIR/${base_name}.vmdk"

    gzip -dc "$img_gz" > "$raw_tmp"
    qemu-img convert -f raw -O vmdk "$raw_tmp" "$vmdk_target"
    rm -f "$raw_tmp"
  done
  echo "✓ VMware .vmdk 轉換完成！"
fi

echo "✓ 產物目錄清單:"
ls -lh "$OUTPUT_DIR"

````

## File: files/etc/uci-defaults/99-custom.sh
````sh
#!/bin/sh
# ==============================================================================
# 首航初始化腳本：開機首次啟動自動執行一次後自我銷毀
# ==============================================================================

LOG_FILE="/tmp/uci-defaults-init.log"
echo "=== 開始執行首航配置 $(date) ===" > "$LOG_FILE"

# 1. 讀取自訂網路與系統設定
NET_CONF="/etc/custom_network_config"
if [ -f "$NET_CONF" ]; then
    . "$NET_CONF"
fi

TARGET_LAN_IP="${CUSTOM_LAN_IP:-192.168.100.1}"
IS_BYPASS="${IS_BYPASS_ROUTER:-false}"
GATEWAY="${GATEWAY_IP:-192.168.100.2}"
DNS_LIST="${DNS_SERVERS:-192.168.100.2 8.8.8.8}"
USE_OFFICIAL="${USE_OFFICIAL_REPO:-false}"
FW_SYS="${FW_SYSTEM_TYPE:-ImmortalWrt}"
ENABLE_QUICKSTART="${ENABLE_ISTOREOS_HOME:-false}"

# 2. 首次開機強制將軟體源替換為官方源 (若開啟)
if [ "$USE_OFFICIAL" = "true" ]; then
    echo "正在執行首次開機軟體源官方化..." >> "$LOG_FILE"
    
    if [ "${FW_SYS}" = "OpenWrt" ]; then
        TARGET_DOMAIN="downloads.openwrt.org"
    else
        TARGET_DOMAIN="downloads.immortalwrt.org"
    fi

    for f in /etc/apk/repositories.d/distfeeds.list /etc/apk/repositories; do
        [ -f "$f" ] || continue
        sed -i 's|mirrors.vsean.net/openwrt|'"$TARGET_DOMAIN"'|g' "$f"
        sed -i 's|https://.*/releases/|https://'"$TARGET_DOMAIN"'/releases/|g' "$f"
        sed -i 's|http://.*/releases/|https://'"$TARGET_DOMAIN"'/releases/|g' "$f"
        sed -i 's|https://.*/snapshots/|https://'"$TARGET_DOMAIN"'/snapshots/|g' "$f"
        sed -i 's|http://.*/snapshots/|https://'"$TARGET_DOMAIN"'/snapshots/|g' "$f"
    done

    if [ -d "/etc/opkg" ]; then
        find /etc/opkg/ -type f \( -name "*.conf" -o -name "distfeeds.conf" \) 2>/dev/null | while read -r conf_file; do
            sed -i 's|mirrors.vsean.net/openwrt|'"$TARGET_DOMAIN"'|g' "$conf_file"
            sed -i 's|https://.*/releases/|https://'"$TARGET_DOMAIN"'/releases/|g' "$conf_file"
            sed -i 's|http://.*/releases/|https://'"$TARGET_DOMAIN"'/releases/|g' "$conf_file"
        done
    fi
fi

# 3. 網路與防火牆配置 (旁路由 vs 主路由模式)
if [ "$IS_BYPASS" = "true" ]; then
    echo "套用【旁路由模式】: IP=$TARGET_LAN_IP, GW=$GATEWAY" >> "$LOG_FILE"

    uci set network.lan.proto='static'
    uci set network.lan.ipaddr="$TARGET_LAN_IP"
    uci set network.lan.netmask='255.255.255.0'
    uci set network.lan.gateway="$GATEWAY"
    uci set network.lan.peerdns='0'
    uci -q delete network.lan.dns || true
    for dns_ip in $DNS_LIST; do
        uci add_list network.lan.dns="$dns_ip"
    done
    uci -q delete network.lan.ip6assign || true
    uci set network.lan.delegate='0'

    uci set network.wan.disabled='1' 2>/dev/null || true
    uci set network.wan6.disabled='1' 2>/dev/null || true

    uci set dhcp.lan.ignore='1'
    uci set dhcp.lan.ra='disabled'
    uci set dhcp.lan.dhcpv6='disabled'
    uci set dhcp.lan.ndp='disabled'

    uci set firewall.@defaults[0].forward='ACCEPT'
    uci set firewall.@defaults[0].flow_offloading='0'
    uci set firewall.@defaults[0].flow_offloading_hw='0'

    LAN_ZONE_INDEX=$(uci show firewall 2>/dev/null | grep -E "\.name='lan'" | cut -d'.' -f2 2>/dev/null | head -n 1)
    [ -z "$LAN_ZONE_INDEX" ] && LAN_ZONE_INDEX="@zone[0]"
    uci set firewall."$LAN_ZONE_INDEX".forward='ACCEPT'
    uci set firewall."$LAN_ZONE_INDEX".mtu_fix='1'
    uci set firewall."$LAN_ZONE_INDEX".masq='1'

    cat << 'SYSCTL' > /etc/sysctl.d/99-universal-bypass.conf
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.ip_forward = 1
SYSCTL
    sysctl -p /etc/sysctl.d/99-universal-bypass.conf >/dev/null 2>&1 || true

else
    echo "套用【標準主路由模式】: LAN IP=$TARGET_LAN_IP" >> "$LOG_FILE"
    uci set network.lan.proto='static'
    uci set network.lan.ipaddr="$TARGET_LAN_IP"
    uci set network.lan.netmask='255.255.255.0'
    uci -q delete network.lan.gateway
    uci -q delete network.lan.dns
    uci set dhcp.lan.ignore='0'
fi

# 4. 防火牆允許入站訪問
uci set firewall.@zone[0].input='ACCEPT'
uci set firewall.@zone[1].input='ACCEPT' 2>/dev/null || true

# 5. 【daeuniverse 服務自動啟動】(按照官方步驟 4 執行)
# honk 服務
if [ -x "/usr/bin/honk-core" ] || [ -f "/etc/init.d/honk" ]; then
    echo "正在根據官方規範啟用 honk 服務..." >> "$LOG_FILE"
    uci set honk.config.enabled='1' 2>/dev/null || true
    uci commit honk 2>/dev/null || true
    /etc/init.d/honk enable 2>/dev/null || true
    /etc/init.d/honk restart 2>/dev/null || true
fi

# dae 服務
if [ -x "/usr/bin/dae" ] || [ -f "/etc/init.d/dae" ]; then
    echo "正在根據官方規範啟用 dae 服務..." >> "$LOG_FILE"
    uci set dae.config.enabled='1' 2>/dev/null || true
    uci commit dae 2>/dev/null || true
    /etc/init.d/dae enable 2>/dev/null || true
    /etc/init.d/dae restart 2>/dev/null || true
fi

# 6. iStoreOS 首頁跳轉 (若啟用)
if [ "$ENABLE_QUICKSTART" = "true" ] || [ -f "/usr/share/luci/menu.d/luci-app-quickstart.json" ]; then
    uci set luci.main.default_node="admin/quickstart" 2>/dev/null || true
    rm -rf /tmp/luci-indexcache /tmp/luci-modulecache/ 2>/dev/null || true
fi

uci commit network
uci commit dhcp
uci commit firewall
uci commit luci 2>/dev/null || true

echo "=== 首航配置完成 ===" >> "$LOG_FILE"
exit 0

````

## File: .github/workflows/build-firmware.yml
````yml
name: 構建 OpenWrt / ImmortalWrt 自訂韌體

on:
  workflow_dispatch:
    inputs:
      firmware_type:
        description: '選擇韌體系統分支'
        required: true
        type: choice
        default: 'OpenWrt'
        options:
          - 'OpenWrt'
          - 'ImmortalWrt'

      luci_version:
        description: '韌體版本 (預設 auto 自動抓取最新正式版；亦可自訂輸入如: 25.12.6, 25.12.2)'
        required: true
        default: 'auto'
        type: string

      rootfs_size_g:
        description: '軟體包分區空間大小 (單位：GB，請直接輸入數字，例如 1 或 2)'
        required: true
        default: '1'
        type: string

      device_model:
        description: '請直接從下拉選單選擇你的設備型號'
        required: true
        type: choice
        default: 'x86_generic: [x86] 標準軟路由 / 工控機 (N100, J4125) / 虛擬機 (PVE, ESXi, PC)'
        options:
          # --- AUTO_DEVICES_START ---
          - 'x86_generic: [x86] 標準軟路由 / 工控機 (N100, J4125) / 虛擬機 (PVE, ESXi, PC)'
          - 'x86_legacy: [x86] 傳統 BIOS 引導舊主機 (Legacy MBR)'
          - 'nanopi_r2s: [友善] NanoPi R2S (雙千兆經典軟路由)'
          - 'nanopi_r2c: [友善] NanoPi R2C (雙千兆軟路由)'
          - 'nanopi_r4s: [友善] NanoPi R4S (RK3399 高效軟路由)'
          - 'nanopi_r4se: [友善] NanoPi R4SE (內建 eMMC 高效軟路由)'
          - 'nanopi_r5s: [友善] NanoPi R5S (三網口 雙 2.5G 軟路由)'
          - 'nanopi_r5c: [友善] NanoPi R5C (雙 2.5G 迷你軟路由)'
          - 'nanopi_r6s: [友善] NanoPi R6S (RK3588 雙 2.5G 旗艦軟路由)'
          - 'nanopi_r6c: [友善] NanoPi R6C (RK3588 旗艦軟路由)'
          - 'rpi_4: [樹莓派] Raspberry Pi 4 Model B / CM4'
          - 'rpi_5: [樹莓派] Raspberry Pi 5 (新一代高效單板電腦)'
          - 'rpi_3: [樹莓派] Raspberry Pi 3 Model B / B+'
          - 'redmi_ax6000: [紅米] Redmi AX6000 (MT7986 旗艦家用路由)'
          - 'xiaomi_ax3000t: [小米] 小米路由器 AX3000T (高 CP 值 Wi-Fi 6)'
          - 'xiaomi_wr30u: [小米] 小米路由器 WR30U (一般版 / 電信運營商版)'
          - 'redmi_ax3200: [紅米] Redmi AX3200 / 小米 AX6S'
          - 'xiaomi_4a_gigabit: [小米] 小米路由器 4A 千兆版 (MT7621)'
          - 'glinet_mt3000: [GL.iNet] GL-MT3000 (Beryl AX 便攜旅行路由)'
          - 'glinet_mt6000: [GL.iNet] GL-MT6000 (Flint 2 雙 2.5G 旗艦路由)'
          - 'glinet_mt2500: [GL.iNet] GL-MT2500 / MT2500A (Brume 2 雙網口網關)'
          - 'glinet_axt1800: [GL.iNet] GL-AXT1800 (Slate AX 三頻旅行路由)'
          - 'glinet_ax1800: [GL.iNet] GL-AX1800 (Flint 雙頻 Wi-Fi 6 路由)'
          - 'asus_tuf_ax4200: [華碩 ASUS] asus_tuf-ax4200 (mediatek/filogic)'
          - 'tplink_xdr6088: [TP-Link] TL-XDR6088 (雙 2.5G 旗艦 Wi-Fi 6)'
          - 'qihoo_360t7: [360] qihoo_360t7 (mediatek/filogic)'
          - 'jcg_q30pro: [捷稀] JCG Q30 Pro (MT7981 Wi-Fi 6)'
          - 'phicomm_k2p: [斐訊] Phicomm K2P (MT7621 經典千兆神機)'
          - 'asus_rt_ac3100: [華碩 ASUS] asus_rt-ac3100 (bcm53xx/generic)'
          - 'asus_rt_ac56u: [華碩 ASUS] asus_rt-ac56u (bcm53xx/generic)'
          - 'asus_rt_ac68u: [華碩 ASUS] asus_rt-ac68u (bcm53xx/generic)'
          - 'asus_rt_ac87u: [華碩 ASUS] asus_rt-ac87u (bcm53xx/generic)'
          - 'asus_rt_ac88u: [華碩 ASUS] asus_rt-ac88u (bcm53xx/generic)'
          - 'asus_rt_n18u: [華碩 ASUS] asus_rt-n18u (bcm53xx/generic)'
          - 'xiaomi_redmi_router_ax6s: [小米] xiaomi_redmi-router-ax6s (mediatek/mt7622)'
          - 'asus_rt_ax59u: [華碩 ASUS] asus_rt-ax59u (mediatek/filogic)'
          - 'asus_tuf_ax6000: [華碩 ASUS] asus_tuf-ax6000 (mediatek/filogic)'
          - 'glinet_gl_mt2500: [GL.iNet] GL-MT2500 / MT2500A (Brume 2 雙網口網關)'
          - 'glinet_gl_mt3000: [GL.iNet] GL-MT3000 (Beryl AX 便攜旅行路由)'
          - 'glinet_gl_mt6000: [GL.iNet] GL-MT6000 (Flint 2 雙 2.5G 旗艦路由)'
          - 'glinet_gl_x3000: [GL.iNet] glinet_gl-x3000 (mediatek/filogic)'
          - 'glinet_gl_xe3000: [GL.iNet] glinet_gl-xe3000 (mediatek/filogic)'
          - 'xiaomi_mi_router_ax3000t: [小米] 小米路由器 AX3000T (高 CP 值 Wi-Fi 6)'
          - 'xiaomi_mi_router_ax3000t_ubootmod: [小米] xiaomi_mi-router-ax3000t-ubootmod (mediatek/filogic)'
          - 'xiaomi_mi_router_wr30u_stock: [小米] xiaomi_mi-router-wr30u-stock (mediatek/filogic)'
          - 'xiaomi_mi_router_wr30u_ubootmod: [小米] xiaomi_mi-router-wr30u-ubootmod (mediatek/filogic)'
          - 'xiaomi_redmi_router_ax6000_stock: [小米] xiaomi_redmi-router-ax6000-stock (mediatek/filogic)'
          - 'xiaomi_redmi_router_ax6000_ubootmod: [小米] xiaomi_redmi-router-ax6000-ubootmod (mediatek/filogic)'
          - 'asus_onhub: [華碩 ASUS] asus_onhub (ipq806x/chromium)'
          - 'xiaomi_mi_router_hd: [小米] xiaomi_mi-router-hd (ipq806x/generic)'
          - 'rpi_2: [樹莓派] rpi-2 (bcm27xx/bcm2709)'
          - 'rpi: [樹莓派] rpi (bcm27xx/bcm2708)'
          - 'friendlyarm_nanopc_t4: [友善 NanoPi] friendlyarm_nanopc-t4 (rockchip/armv8)'
          - 'friendlyarm_nanopc_t6: [友善 NanoPi] friendlyarm_nanopc-t6 (rockchip/armv8)'
          - 'friendlyarm_nanopi_r2c: [友善] NanoPi R2C (雙千兆軟路由)'
          - 'friendlyarm_nanopi_r2c_plus: [友善 NanoPi] friendlyarm_nanopi-r2c-plus (rockchip/armv8)'
          - 'friendlyarm_nanopi_r2s: [友善] NanoPi R2S (雙千兆經典軟路由)'
          - 'friendlyarm_nanopi_r3s: [友善 NanoPi] friendlyarm_nanopi-r3s (rockchip/armv8)'
          - 'friendlyarm_nanopi_r4s: [友善] NanoPi R4S (RK3399 高效軟路由)'
          - 'friendlyarm_nanopi_r4s_enterprise: [友善 NanoPi] friendlyarm_nanopi-r4s-enterprise (rockchip/armv8)'
          - 'friendlyarm_nanopi_r4se: [友善] NanoPi R4SE (內建 eMMC 高效軟路由)'
          - 'friendlyarm_nanopi_r5c: [友善] NanoPi R5C (雙 2.5G 迷你軟路由)'
          - 'friendlyarm_nanopi_r5s: [友善] NanoPi R5S (三網口 雙 2.5G 軟路由)'
          - 'friendlyarm_nanopi_r6c: [友善] NanoPi R6C (RK3588 旗艦軟路由)'
          - 'friendlyarm_nanopi_r6s: [友善] NanoPi R6S (RK3588 雙 2.5G 旗艦軟路由)'
          - 'glinet_gl_mv1000: [GL.iNet] glinet_gl-mv1000 (mvebu/cortexa53)'
          - 'asus_rt_ax89x: [Asus] asus_rt-ax89x (qualcommax/ipq807x)'
          - 'redmi_ax6: [紅米] redmi_ax6 (qualcommax/ipq807x)'
          - 'redmi_ax6_stock: [紅米] redmi_ax6-stock (qualcommax/ipq807x)'
          - 'xiaomi_ax3600: [小米] xiaomi_ax3600 (qualcommax/ipq807x)'
          - 'xiaomi_ax3600_stock: [小米] xiaomi_ax3600-stock (qualcommax/ipq807x)'
          - 'xiaomi_ax9000: [小米] xiaomi_ax9000 (qualcommax/ipq807x)'
          - 'asus_rp_n53: [華碩 ASUS] asus_rp-n53 (ramips/mt7620)'
          - 'asus_rt_ac51u: [華碩 ASUS] asus_rt-ac51u (ramips/mt7620)'
          - 'asus_rt_ac54u: [華碩 ASUS] asus_rt-ac54u (ramips/mt7620)'
          - 'asus_rt_n14u: [華碩 ASUS] asus_rt-n14u (ramips/mt7620)'
          - 'glinet_gl_mt300a: [GL.iNet] glinet_gl-mt300a (ramips/mt7620)'
          - 'glinet_gl_mt300n: [GL.iNet] glinet_gl-mt300n (ramips/mt7620)'
          - 'glinet_gl_mt750: [GL.iNet] glinet_gl-mt750 (ramips/mt7620)'
          - 'xiaomi_miwifi_mini: [小米] xiaomi_miwifi-mini (ramips/mt7620)'
          - 'asus_rt_ac1200: [華碩 ASUS] asus_rt-ac1200 (ramips/mt76x8)'
          - 'asus_rt_ac1200_v2: [華碩 ASUS] asus_rt-ac1200-v2 (ramips/mt76x8)'
          - 'asus_rt_n12_vp_b1: [華碩 ASUS] asus_rt-n12-vp-b1 (ramips/mt76x8)'
          - 'glinet_gl_mt300n_v2: [GL.iNet] glinet_gl-mt300n-v2 (ramips/mt76x8)'
          - 'glinet_microuter_n300: [GL.iNet] glinet_microuter-n300 (ramips/mt76x8)'
          - 'glinet_vixmini: [GL.iNet] glinet_vixmini (ramips/mt76x8)'
          - 'xiaomi_mi_ra75: [小米] xiaomi_mi-ra75 (ramips/mt76x8)'
          - 'xiaomi_mi_router_4a_100m: [小米] xiaomi_mi-router-4a-100m (ramips/mt76x8)'
          - 'xiaomi_mi_router_4a_100m_intl: [小米] xiaomi_mi-router-4a-100m-intl (ramips/mt76x8)'
          - 'xiaomi_mi_router_4a_100m_intl_v2: [小米] xiaomi_mi-router-4a-100m-intl-v2 (ramips/mt76x8)'
          - 'xiaomi_mi_router_4c: [小米] xiaomi_mi-router-4c (ramips/mt76x8)'
          - 'xiaomi_miwifi_3c: [小米] xiaomi_miwifi-3c (ramips/mt76x8)'
          - 'xiaomi_miwifi_nano: [小米] xiaomi_miwifi-nano (ramips/mt76x8)'
          - 'asus_rp_ac56: [華碩 ASUS] asus_rp-ac56 (ramips/mt7621)'
          - 'asus_rp_ac87: [華碩 ASUS] asus_rp-ac87 (ramips/mt7621)'
          - 'asus_rt_ac57u_v1: [華碩 ASUS] asus_rt-ac57u-v1 (ramips/mt7621)'
          - 'asus_rt_ac65p: [華碩 ASUS] asus_rt-ac65p (ramips/mt7621)'
          - 'asus_rt_ac85p: [華碩 ASUS] asus_rt-ac85p (ramips/mt7621)'
          - 'asus_rt_ax53u: [華碩 ASUS] asus_rt-ax53u (ramips/mt7621)'
          - 'asus_rt_ax54: [華碩 ASUS] asus_rt-ax54 (ramips/mt7621)'
          - 'asus_rt_n56u_b1: [華碩 ASUS] asus_rt-n56u-b1 (ramips/mt7621)'
          - 'glinet_gl_mt1300: [GL.iNet] glinet_gl-mt1300 (ramips/mt7621)'
          - 'xiaomi_mi_router_3_pro: [小米] xiaomi_mi-router-3-pro (ramips/mt7621)'
          - 'xiaomi_mi_router_3g: [小米] xiaomi_mi-router-3g (ramips/mt7621)'
          - 'xiaomi_mi_router_3g_v2: [小米] xiaomi_mi-router-3g-v2 (ramips/mt7621)'
          - 'xiaomi_mi_router_4: [小米] xiaomi_mi-router-4 (ramips/mt7621)'
          - 'xiaomi_mi_router_4a_gigabit: [小米] 小米路由器 4A 千兆版 (MT7621)'
          - 'xiaomi_mi_router_4a_gigabit_v2: [小米] xiaomi_mi-router-4a-gigabit-v2 (ramips/mt7621)'
          - 'xiaomi_mi_router_ac2100: [小米] xiaomi_mi-router-ac2100 (ramips/mt7621)'
          - 'xiaomi_mi_router_cr6606: [小米] xiaomi_mi-router-cr6606 (ramips/mt7621)'
          - 'xiaomi_mi_router_cr6608: [小米] xiaomi_mi-router-cr6608 (ramips/mt7621)'
          - 'xiaomi_mi_router_cr6609: [小米] xiaomi_mi-router-cr6609 (ramips/mt7621)'
          - 'xiaomi_redmi_router_ac2100: [小米] xiaomi_redmi-router-ac2100 (ramips/mt7621)'
          - 'asus_map_ac2200: [華碩 ASUS] asus_map-ac2200 (ipq40xx/generic)'
          - 'asus_rt_ac42u: [華碩 ASUS] asus_rt-ac42u (ipq40xx/generic)'
          - 'asus_rt_ac58u: [華碩 ASUS] asus_rt-ac58u (ipq40xx/generic)'
          - 'glinet_gl_a1300: [GL.iNet] glinet_gl-a1300 (ipq40xx/generic)'
          - 'glinet_gl_ap1300: [GL.iNet] glinet_gl-ap1300 (ipq40xx/generic)'
          - 'glinet_gl_b1300: [GL.iNet] glinet_gl-b1300 (ipq40xx/generic)'
          - 'glinet_gl_b2200: [GL.iNet] glinet_gl-b2200 (ipq40xx/generic)'
          - 'friendlyarm_nanopi_neo_plus2: [友善 NanoPi] friendlyarm_nanopi-neo-plus2 (sunxi/cortexa53)'
          - 'friendlyarm_nanopi_neo2: [友善 NanoPi] friendlyarm_nanopi-neo2 (sunxi/cortexa53)'
          - 'friendlyarm_nanopi_r1s_h5: [友善 NanoPi] friendlyarm_nanopi-r1s-h5 (sunxi/cortexa53)'
          - 'friendlyarm_nanopi_m1_plus: [友善 NanoPi] friendlyarm_nanopi-m1-plus (sunxi/cortexa7)'
          - 'friendlyarm_nanopi_neo: [友善 NanoPi] friendlyarm_nanopi-neo (sunxi/cortexa7)'
          - 'friendlyarm_nanopi_neo_air: [友善 NanoPi] friendlyarm_nanopi-neo-air (sunxi/cortexa7)'
          - 'friendlyarm_nanopi_r1: [友善 NanoPi] friendlyarm_nanopi-r1 (sunxi/cortexa7)'
          - 'friendlyarm_zeropi: [友善 NanoPi] friendlyarm_zeropi (sunxi/cortexa7)'
          - 'glinet_gl_ar300m_nand: [GL.iNet] glinet_gl-ar300m-nand (ath79/nand)'
          - 'glinet_gl_ar300m_nor: [GL.iNet] glinet_gl-ar300m-nor (ath79/nand)'
          - 'glinet_gl_ar750s_nor: [GL.iNet] glinet_gl-ar750s-nor (ath79/nand)'
          - 'glinet_gl_ar750s_nor_nand: [GL.iNet] glinet_gl-ar750s-nor-nand (ath79/nand)'
          - 'glinet_gl_e750: [GL.iNet] glinet_gl-e750 (ath79/nand)'
          - 'glinet_gl_s200_nor: [GL.iNet] glinet_gl-s200-nor (ath79/nand)'
          - 'glinet_gl_s200_nor_nand: [GL.iNet] glinet_gl-s200-nor-nand (ath79/nand)'
          - 'glinet_gl_x1200_nor: [GL.iNet] glinet_gl-x1200-nor (ath79/nand)'
          - 'glinet_gl_x1200_nor_nand: [GL.iNet] glinet_gl-x1200-nor-nand (ath79/nand)'
          - 'glinet_gl_xe300: [GL.iNet] glinet_gl-xe300 (ath79/nand)'
          - 'asus_pl_ac56: [華碩 ASUS] asus_pl-ac56 (ath79/generic)'
          - 'asus_rp_ac51: [華碩 ASUS] asus_rp-ac51 (ath79/generic)'
          - 'asus_rp_ac66: [華碩 ASUS] asus_rp-ac66 (ath79/generic)'
          - 'asus_rt_ac59u: [華碩 ASUS] asus_rt-ac59u (ath79/generic)'
          - 'asus_rt_ac59u_v2: [華碩 ASUS] asus_rt-ac59u-v2 (ath79/generic)'
          - 'asus_zenwifi_cd6n: [華碩 ASUS] asus_zenwifi-cd6n (ath79/generic)'
          - 'asus_zenwifi_cd6r: [華碩 ASUS] asus_zenwifi-cd6r (ath79/generic)'
          - 'glinet_6408: [GL.iNet] glinet_6408 (ath79/generic)'
          - 'glinet_6416: [GL.iNet] glinet_6416 (ath79/generic)'
          - 'glinet_gl_ar150: [GL.iNet] glinet_gl-ar150 (ath79/generic)'
          - 'glinet_gl_ar300m_lite: [GL.iNet] glinet_gl-ar300m-lite (ath79/generic)'
          - 'glinet_gl_ar300m16: [GL.iNet] glinet_gl-ar300m16 (ath79/generic)'
          - 'glinet_gl_ar750: [GL.iNet] glinet_gl-ar750 (ath79/generic)'
          - 'glinet_gl_mifi: [GL.iNET] glinet_gl-mifi (ath79/generic)'
          - 'glinet_gl_usb150: [GL.iNET] glinet_gl-usb150 (ath79/generic)'
          - 'glinet_gl_x300b: [GL.iNet] glinet_gl-x300b (ath79/generic)'
          - 'glinet_gl_x750: [GL.iNet] glinet_gl-x750 (ath79/generic)'
          - 'qihoo_c301: [360] qihoo_c301 (ath79/generic)'
          - 'xiaomi_aiot_ac2350: [小米] xiaomi_aiot-ac2350 (ath79/generic)'
          - 'xiaomi_mi_router_4q: [小米] xiaomi_mi-router-4q (ath79/generic)'
          - 'asus_rt_ac53u: [華碩 ASUS] asus_rt-ac53u (bcm47xx/mips74k)'
          - 'asus_rt_n14uhp: [華碩 ASUS] asus_rt-n14uhp (bcm47xx/mips74k)'
          - 'asus_rt_n15u: [華碩 ASUS] asus_rt-n15u (bcm47xx/mips74k)'
          - 'asus_rt_n16: [華碩 ASUS] asus_rt-n16 (bcm47xx/mips74k)'
          - 'asus_rt_n66u: [華碩 ASUS] asus_rt-n66u (bcm47xx/mips74k)'
          - 'asus_rt_n66w: [華碩 ASUS] asus_rt-n66w (bcm47xx/mips74k)'
          - 'asus_gt_ac5300: [華碩 ASUS] asus_gt-ac5300 (bcm4908/generic)'
          - 'asus_rt_n56u: [華碩 ASUS] asus_rt-n56u (ramips/rt3883)'
          # --- AUTO_DEVICES_END ---

      use_official_repo:
        description: '【軟體源】是否改為官方原廠源 (針對 ImmortalWrt 預設鏡像替換為官方 downloads 源)'
        required: false
        type: boolean
        default: false

      is_bypass_router:
        description: '【旁路由開關】是否作為旁路由 / 二級網關模式 (預設不開啟；勾選為開啟)'
        required: false
        type: boolean
        default: false

      lan_ip:
        description: '本機 LAN IP (主路由預設 192.168.100.1；若為旁路由請輸入同網段固定 IP 如 192.168.100.1)'
        required: false
        default: '192.168.100.1'
        type: string

      gateway_ip:
        description: '【旁路由專用】主路由器網關 IP (旁路由需指向主路由 IP，例如: 192.168.100.2)'
        required: false
        default: '192.168.100.2'
        type: string

      dns_servers:
        description: '【旁路由專用】自訂 DNS 伺服器 (多個請用空格分開，例如: 192.168.100.2 8.8.8.8)'
        required: false
        default: '192.168.100.2 8.8.8.8'
        type: string

      include_docker:
        description: '是否整合 Docker 與 Dockerman 容器介面'
        required: false
        type: boolean
        default: false

      enable_pppoe:
        description: '【主路由專用】是否啟用 WAN 端 PPPoE 撥號 (旁路由請保持 false)'
        required: false
        type: boolean
        default: false

      pppoe_account:
        description: 'PPPoE 撥號帳號 (未啟用可留空)'
        required: false
        default: ''
        type: string

      pppoe_password:
        description: 'PPPoE 撥號密碼 (未啟用可留空)'
        required: false
        default: ''
        type: string

jobs:
  build:
    name: 構建韌體 (${{ inputs.firmware_type }})
    runs-on: ubuntu-24.04
    permissions:
      contents: write

    steps:
      - name: 檢出專案代碼
        uses: actions/checkout@v4

      - name: 安裝編譯相依套件
        run: |
          sudo apt-get update
          sudo apt-get install -y build-essential libncurses5-dev zlib1g-dev gawk git \
            gettext libssl-dev xsltproc wget unzip python3 zstd file jq curl qemu-utils \
            genisoimage dosfstools mtools xorriso p7zip-full
          
          if ! command -v mkisofs &>/dev/null && command -v genisoimage &>/dev/null; then
            sudo ln -s "$(which genisoimage)" /usr/local/bin/mkisofs
          fi

      - name: 解析與自動讀取韌體版本
        id: resolve_version
        run: |
          chmod +x shell/fetch-versions.sh
          INPUT_VER="${{ inputs.luci_version }}"
          FW_TYPE="${{ inputs.firmware_type }}"
          
          if [[ "$INPUT_VER" == "auto" || "$INPUT_VER" == "latest" || -z "$INPUT_VER" ]]; then
            echo "正在查詢 $FW_TYPE 最新正式發布版本..."
            DETECTED_VER=$(./shell/fetch-versions.sh "$FW_TYPE" latest)
            echo "✓ 選定最新版本: $DETECTED_VER"
            echo "version=$DETECTED_VER" >> $GITHUB_OUTPUT
          else
            echo "使用指定版本: $INPUT_VER"
            echo "version=$INPUT_VER" >> $GITHUB_OUTPUT
          fi

      - name: 執行韌體生成構建
        id: run_builder
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          FIRMWARE_TYPE: ${{ inputs.firmware_type }}
          VERSION: ${{ steps.resolve_version.outputs.version }}
          DEVICE_MODEL: ${{ inputs.device_model }}
          ROOTFS_SIZE_G: ${{ inputs.rootfs_size_g }}
          INCLUDE_DOCKER: ${{ inputs.include_docker }}
          USE_OFFICIAL_REPO: ${{ inputs.use_official_repo }}
          IS_BYPASS_ROUTER: ${{ inputs.is_bypass_router }}
          LAN_IP: ${{ inputs.lan_ip }}
          GATEWAY_IP: ${{ inputs.gateway_ip }}
          DNS_SERVERS: ${{ inputs.dns_servers }}
          ENABLE_PPPOE: ${{ inputs.enable_pppoe }}
          PPPOE_ACCOUNT: ${{ inputs.pppoe_account }}
          PPPOE_PASSWORD: ${{ inputs.pppoe_password }}
        run: |
          chmod +x build.sh
          chmod +x shell/custom-packages.sh
          chmod +x files/etc/uci-defaults/99-custom.sh
          ./build.sh

      - name: 產生校驗碼、外掛清單與構建摘要
        id: summary
        run: |
          cd output
          sha256sum * > sha256sums.txt
          
          if [ -f custom_packages.txt ]; then
            PKGS_MD=$(sed 's/^/- `/' custom_packages.txt | sed 's/$/`/')
          else
            PKGS_MD="- 官方標準基礎組件"
          fi
          
          echo "### 構建成果摘要 🚀" >> $GITHUB_STEP_SUMMARY
          echo "- **系統分支**: ${{ inputs.firmware_type }}" >> $GITHUB_STEP_SUMMARY
          echo "- **固件版本**: ${{ steps.resolve_version.outputs.version }}" >> $GITHUB_STEP_SUMMARY
          echo "- **設備型號**: ${{ inputs.device_model }}" >> $GITHUB_STEP_SUMMARY
          echo "- **軟體包分區大小**: ${{ inputs.rootfs_size_g }} GB" >> $GITHUB_STEP_SUMMARY
          
          if [ "${{ inputs.firmware_type }}" = "OpenWrt" ]; then
            echo "- **軟體源配置**: 官方原廠源 (downloads.openwrt.org)" >> $GITHUB_STEP_SUMMARY
          elif [ "${{ inputs.use_official_repo }}" = "true" ]; then
            echo "- **軟體源配置**: 官方原廠源 (downloads.immortalwrt.org)" >> $GITHUB_STEP_SUMMARY
          else
            echo "- **軟體源配置**: 系統預設鏡像源" >> $GITHUB_STEP_SUMMARY
          fi

          if [ "${{ inputs.is_bypass_router }}" = "true" ]; then
            echo "- **網路模式**: 🛡️ 旁路由 / 網關模式 (已關閉 DHCP，啟用 NAT 偽裝)" >> $GITHUB_STEP_SUMMARY
            echo "- **本機 LAN IP**: http://${{ inputs.lan_ip }}" >> $GITHUB_STEP_SUMMARY
            echo "- **主路由網關**: ${{ inputs.gateway_ip }}" >> $GITHUB_STEP_SUMMARY
            echo "- **自訂 DNS**: ${{ inputs.dns_servers }}" >> $GITHUB_STEP_SUMMARY
          else
            echo "- **網路模式**: 🌐 標準主路由模式 (DHCP 啟用)" >> $GITHUB_STEP_SUMMARY
            echo "- **管理網址**: http://${{ inputs.lan_ip }}" >> $GITHUB_STEP_SUMMARY
          fi
          echo "- **預設帳號**: \`root\`" >> $GITHUB_STEP_SUMMARY
          echo "- **預設密碼**: \`無密碼（直接留空登入）\`" >> $GITHUB_STEP_SUMMARY
          echo "" >> $GITHUB_STEP_SUMMARY
          echo "#### 📦 本次自訂集成軟體包" >> $GITHUB_STEP_SUMMARY
          echo "$PKGS_MD" >> $GITHUB_STEP_SUMMARY
          echo "" >> $GITHUB_STEP_SUMMARY
          echo "#### 🔒 檔案 SHA256 校驗表" >> $GITHUB_STEP_SUMMARY
          echo '```text' >> $GITHUB_STEP_SUMMARY
          cat sha256sums.txt >> $GITHUB_STEP_SUMMARY
          echo '```' >> $GITHUB_STEP_SUMMARY
          
          echo "hashes<<EOF" >> $GITHUB_OUTPUT
          cat sha256sums.txt >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT

          echo "pkgs_list<<EOF" >> $GITHUB_OUTPUT
          echo "$PKGS_MD" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT

      - name: 上傳韌體構建產物至 Artifacts (保留90天)
        uses: actions/upload-artifact@v4
        with:
          name: ${{ inputs.firmware_type }}-${{ steps.resolve_version.outputs.version }}-${{ inputs.rootfs_size_g }}G
          path: output/*

      # ==============================================================================
      # 自動正式發布至 GitHub Releases (永久保存)
      # ==============================================================================
      - name: 自動發布至 GitHub Releases
        uses: softprops/action-gh-release@v2
        if: ${{ success() }}
        with:
          tag_name: ${{ inputs.firmware_type }}-${{ steps.resolve_version.outputs.version }}-build${{ github.run_number }}
          name: ${{ inputs.firmware_type }} ${{ steps.resolve_version.outputs.version }} (${{ inputs.device_model }})
          body: |
            ### 🚀 韌體發布資訊
            - **韌體系統**: ${{ inputs.firmware_type }}
            - **系統版本**: ${{ steps.resolve_version.outputs.version }}
            - **硬體設備**: ${{ inputs.device_model }}
            - **磁碟空間**: ${{ inputs.rootfs_size_g }} GB
            - **軟體源配置**: ${{ inputs.firmware_type == 'OpenWrt' && '官方原廠源 (downloads.openwrt.org)' || (inputs.use_official_repo && '官方原廠源 (downloads.immortalwrt.org)' || '系統預設鏡像源') }}
            - **網路模式**: ${{ inputs.is_bypass_router && '🛡️ 旁路由模式 (DHCP已關閉，NAT偽裝已開啟)' || '🌐 主路由模式' }}
            - **管理網址 (LAN IP)**: `http://${{ inputs.lan_ip }}`
            - **主路由網關 (Gateway)**: `${{ inputs.gateway_ip }}`
            - **自訂 DNS**: `${{ inputs.dns_servers }}`

            ### 🔑 預設登入認證資訊
            - **Web 管理網址**: `http://${{ inputs.lan_ip }}`
            - **使用者名稱 (User)**: `root`
            - **登入密碼 (Password)**: `無密碼（密碼欄留空，直接按登入即可）`

            ### 📦 本次自訂集成軟體包清單
            ${{ steps.summary.outputs.pkgs_list }}

            #### 🔒 SHA256 檔案校驗碼
            ```text
            ${{ steps.summary.outputs.hashes }}
            ```
          files: output/*

````

## File: .github/workflows/combine-code.yml
````yml
name: Generate All Codebase to MD

on:
  push:
    branches:
      - main
    paths-ignore:
      - 'combined_project_code.md' # 避免此檔案自身更新引發無限循環
  workflow_dispatch: # 支援在 GitHub 網頁上手動觸發執行

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Combine All Files into MD
        run: |
          OUT_FILE="combined_project_code.md"
          echo "# Complete Project Codebase" > "$OUT_FILE"
          echo "Generated on: $(date)" >> "$OUT_FILE"
          echo "" >> "$OUT_FILE"

          # 遍歷專案內的所有檔案，排除依賴、Git 歷史、打包產物及二進位檔案
          find . -type f \
            -not -path "*/node_modules/*" \
            -not -path "*/.git/*" \
            -not -path "*/dist/*" \
            -not -name "package-lock.json" \
            -not -name "yarn.lock" \
            -not -name "pnpm-lock.yaml" \
            -not -name "$OUT_FILE" \
            -not -name "*.png" \
            -not -name "*.jpg" \
            -not -name "*.jpeg" \
            -not -name "*.gif" \
            -not -name "*.ico" \
            -not -name "*.woff*" \
            -not -name "*.ttf" | while read -r file; do
              
              # 取得相對路徑與副檔名
              rel_path="${file#./}"
              ext="${file##*.}"
              
              # 如果無副檔名，清除變數避免格式混亂
              if [ "$ext" = "$rel_path" ]; then
                ext=""
              fi
              
              # 寫入檔案標題
              echo "## File: $rel_path" >> "$OUT_FILE"
              # 使用四個反單引號（````）包裹，防止內部程式碼的三個反單引號造成排版衝突
              echo "\`\`\`\`$ext" >> "$OUT_FILE"
              cat "$file" >> "$OUT_FILE"
              echo "" >> "$OUT_FILE"
              echo "\`\`\`\`" >> "$OUT_FILE"
              echo "" >> "$OUT_FILE"
          done

      - name: Commit and Push changes
        run: |
          git config --local user.email "github-actions[bot]@users.noreply.github.com"
          git config --local user.name "github-actions[bot]"
          git add combined_project_code.md
          
          if git diff --staged --quiet; then
            echo "No changes in codebase."
          else
            git commit -m "docs: auto-generate complete codebase [skip ci]"
            git push origin main
          fi

````

## File: .github/workflows/sync-upstream.yml
````yml
name: 自動同步官方版本與支援設備

on:
  schedule:
    # 每週一 UTC 03:00 (台灣/香港時間 11:00) 自動檢查
    - cron: '0 3 * * 1'
  workflow_dispatch: # 支援在 GitHub 網頁上手動點擊一鍵更新

permissions:
  contents: write

jobs:
  sync-all:
    name: 同步最新版本與設備資料庫
    runs-on: ubuntu-latest

    steps:
      # 使用 SYNC_PAT 檢出專案，賦予寫入 .github/workflows 的權限
      - name: 檢出專案代碼
        uses: actions/checkout@v4
        with:
          token: ${{ secrets.SYNC_PAT }}

      - name: 設定 Python 環境
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      # ----- 步驟 1：檢測 OpenWrt / ImmortalWrt 官方最新版本 -----
      - name: 查詢官方最新發行版本
        id: versions
        run: |
          chmod +x shell/fetch-versions.sh
          OPENWRT_LATEST=$(./shell/fetch-versions.sh openwrt latest)
          IMMORTALWRT_LATEST=$(./shell/fetch-versions.sh immortalwrt latest)
          
          echo "openwrt_latest=$OPENWRT_LATEST" >> $GITHUB_OUTPUT
          echo "immortalwrt_latest=$IMMORTALWRT_LATEST" >> $GITHUB_OUTPUT

      # ----- 步驟 2：同步設備庫並直接改寫 Action 選單 -----
      - name: 執行設備資料庫同步與選單注入腳本
        run: |
          chmod +x shell/sync-devices.py
          python3 shell/sync-devices.py

      # ----- 步驟 3：檢測變更並自動 Commit & Push -----
      - name: 檢測並自動提交推送變更
        id: git_check
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"

          # 同時檢查 devices.json 與 build-firmware.yml 的改動
          if git diff --quiet data/devices.json .github/workflows/build-firmware.yml; then
            echo "設備資料庫與選單已是最新，無需提交變更。"
            echo "updated=false" >> $GITHUB_OUTPUT
          else
            echo "偵測到更新，正在提交變更至儲存庫..."
            git add data/devices.json .github/workflows/build-firmware.yml
            git commit -m "chore(sync): 自動同步官方最新版本與支援設備清單 [skip ci]"
            git push
            echo "updated=true" >> $GITHUB_OUTPUT
          fi

      # ----- 步驟 4：產出整合報告至 Step Summary -----
      - name: 輸出整合執行摘要
        run: |
          DEVICE_COUNT=$(jq 'keys | length' data/devices.json 2>/dev/null || echo "0")
          
          echo "## 🚀 官方上游同步報告" >> $GITHUB_STEP_SUMMARY
          echo "" >> $GITHUB_STEP_SUMMARY
          echo "### 🌐 官方最新正式版本" >> $GITHUB_STEP_SUMMARY
          echo "| 韌體分支 | 最新穩定版本號 |" >> $GITHUB_STEP_SUMMARY
          echo "| :--- | :--- |" >> $GITHUB_STEP_SUMMARY
          echo "| **OpenWrt** | \`${{ steps.versions.outputs.openwrt_latest }}\` |" >> $GITHUB_STEP_SUMMARY
          echo "| **ImmortalWrt** | \`${{ steps.versions.outputs.immortalwrt_latest }}\` |" >> $GITHUB_STEP_SUMMARY
          echo "" >> $GITHUB_STEP_SUMMARY
          echo "### 📱 支援設備資料庫狀態" >> $GITHUB_STEP_SUMMARY
          echo "- **當前支援設備總數**: $DEVICE_COUNT 款" >> $GITHUB_STEP_SUMMARY
          if [ "${{ steps.git_check.outputs.updated }}" = "true" ]; then
            echo "- **選單更新狀態**: ✅ 已自動同步最新設備並更新 Action 下拉選單" >> $GITHUB_STEP_SUMMARY
          else
            echo "- **選單更新狀態**: ℹ️ 目前已是最新狀態，無須變更" >> $GITHUB_STEP_SUMMARY
          fi

````

