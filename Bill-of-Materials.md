Parts for one MoSeq recording box: an 80/20 aluminum cage that holds a depth camera over a 17-inch arena, and the computer that records from it. Quantities are per box. Prices were checked on 2026-11-02 (USD, before shipping and tax) and will drift.

The older spreadsheet version of this list ([Google Sheet](https://docs.google.com/spreadsheets/d/1CiGjz4TB9C6SuoaPUQmMgxWjKxpxEHtX9CNcWyiTFcU/edit?usp=sharing)) is out of date; use this page.

Related pages: [MoSeq Cage](https://github.com/dattalab/moseq2-app/wiki/MoSeq-Cage) (assembly), [Bucket Preparation](https://github.com/dattalab/moseq2-app/wiki/Moseq2-Bucket-Preparation), [kinect2-nidaq](https://github.com/dattalab/kinect2-nidaq/wiki) (Kinect v2 acquisition), [azure-acquire](https://github.com/dattalab/azure-acquire) (Azure Kinect acquisition).

## Choose a camera

The camera determines the acquisition software, the operating system, the camera height and the graphics card. Both cameras are discontinued and are bought new-old-stock or used.

| | **Kinect v2** (recommended) | **Azure Kinect DK** |
| --- | --- | --- |
| Acquisition software | [kinect2-nidaq](https://github.com/dattalab/kinect2-nidaq/wiki) | [azure-acquire](https://github.com/dattalab/azure-acquire) |
| Operating system | Windows 10 or 11 | Ubuntu 18.04, or 22.04 using the workaround in the [azure-acquire README](https://github.com/dattalab/azure-acquire#additional-notes-for-ubuntu-2204-skip-if-you-are-using-ubuntu-1804) |
| Camera face to arena floor | 26.5 in (67.3 cm) | 23.5 in (59.6 cm) |
| Graphics card | Discrete, DirectX 11 (see [Computer](#computer)) | NVIDIA GTX 1070 Ti or faster |
| Price, Nov 2026 | New, sealed: about $75–130 on eBay | Used or new: about $400–700 on eBay; few listings |

## Camera and cables

### Kinect v2

| Part | Qty | Price (Nov 2026) | Notes |
| --- | --- | --- | --- |
| Microsoft Xbox One Kinect ([eBay, new](https://www.ebay.com/sch/i.html?_nkw=Xbox+One+Kinect+sensor+new+sealed&LH_ItemCondition=3)) | 1 | $75–130 new | The listing must say **Xbox One Kinect**. An Xbox 360 Kinect or a first-generation "Kinect for Windows" won't work. Used units marked "tested" with returns accepted are about $25–40 |
| Microsoft Kinect Adapter for Xbox One S and Windows PC, 9J7-00007 ([eBay, new](https://www.ebay.com/sch/i.html?_nkw=Microsoft+Kinect+adapter+9J7-00007&LH_ItemCondition=3)) | 1 | $35–45 new | Required: powers the Kinect and connects it to the computer. Buy the Microsoft-branded kit (hub, power brick and USB cable); skip generic copies. Plug its USB cable straight into the computer: USB extension cords give unreliable results with the Kinect |

### Azure Kinect DK

| Part | Qty | Price (Nov 2026) | Notes |
| --- | --- | --- | --- |
| Microsoft Azure Kinect DK, model 1880 ([eBay](https://www.ebay.com/sch/i.html?_nkw=Microsoft+Azure+Kinect+DK)) | 1 | $400–700 | Check that the listing includes the USB cable and power supply. Many "for Azure Kinect DK" listings are other cameras (such as the Orbbec Femto Bolt); buy only Microsoft's model 1880 |

## Cage

All parts from [8020.net](https://8020.net). For beams and tube, choose **Custom Length** on the product page, enter the length, and add no machining; 80/20 cuts them for $0.98/in (beams) or $2.63/in (tube) plus $3 per cut. Allow about a week to ship. The cage comes to about $755 per box.

| Part | Qty | Price (Nov 2026) | Notes |
| --- | --- | --- | --- |
| [1515](https://8020.net/1515.html) beam, cut to 19.5" | 6 | $22 | Base square and the long sides of the top frame |
| [1515](https://8020.net/1515.html) beam, cut to 18.5" | 2 | $21 | Top-frame crossbars. They sit between the 19.5" top beams with a 0.5" gap at each end; butted tight, the top won't fit onto the posts |
| [1515](https://8020.net/1515.html) beam, cut to 31.5" | 4 | $34 | Posts |
| [14098](https://8020.net/14098.html) corner bracket | 12 | $11.21 | |
| [3455](https://8020.net/3455.html) bolt kit (5/16-18 screw + T-nut) | 60 | $0.92 | 4 per bracket; 12 spare |
| [3368](https://8020.net/3368.html) inside corner connector | 8 | $10.37 | Top-frame corners; screws included |
| [5860](https://8020.net/5860.html) tube clamp | 2 | $51.09 | One holds the camera tube on the crossbar, one holds the camera. Add a third to mount an optogenetics fiber |
| [5035](https://8020.net/5035.html) aluminum tube, 1", cut to 10" | 1 | $29 | Sliding it in the clamp sets the camera height |
| [3202](https://8020.net/3202.html) T-nut, 15-series, 1/4-20, slide-in | 20 | $1.30 | Mounts the tube clamp. Slide-in T-nuts only enter from a beam's open end, so load them before closing it off; most are spares |
| [3068](https://8020.net/3068.html) screw, 1/4-20 × 0.875" | 2 | $0.78 | Mounts the tube clamp to the crossbar. A 0.75" screw only reaches about 2 threads into the T-nut here |
| [3064](https://8020.net/3064.html) screw, 1/4-20 × 0.75" | 20 | $0.37 | Attaches the camera to the lower clamp, and spares |
| [3933](https://8020.net/3933.html) drop-in T-nut, 15-series, 1/4-20 | 4 | $1.30 | Can be added after the cage is built |

Use 15-series hardware throughout. 10-series T-nuts (such as the one in the 3471 bolt kit) slide into a 15-series slot but grip only about two-thirds as much of its lips.

## Arena

| Part | Qty | Price (Nov 2026) | Notes |
| --- | --- | --- | --- |
| US Plastic 14317 black polyethylene tank, 17" × 14" ([usplastic.com](https://www.usplastic.com/catalog/item.aspx?itemid=120721)) | 2 | $177.61 | One to clean while the other is in use. Sand and paint it before use; see [Bucket Preparation](https://github.com/dattalab/moseq2-app/wiki/Moseq2-Bucket-Preparation) |

## Computer

One computer per box; the Kinect v2 software runs one camera per computer. What makes a computer work:

- **A discrete graphics card.** The camera's raw data is turned into depth images on the graphics card, and built-in graphics drop frames. For the Kinect v2, any NVIDIA GTX 1000-series or newer, any NVIDIA RTX or Titan, or AMD Radeon 5000–7000 series. For the Azure Kinect, a GTX 1070 Ti or faster.
- **A USB 3 port on an Intel or Renesas controller**, on the back of the computer, for the camera alone. The Kinect v2 reserves most of a USB 3 controller's bandwidth. Most Intel desktops qualify; add-on ports from other makers (ASMedia) often don't.
- **At least 2 TB of SSD.** A 30-minute session is about 23.5 GB. Disk speed doesn't matter; depth-only recording is about 13 MB/s.
- **The operating system for your camera:** Windows 10 or 11 (Kinect v2), or Ubuntu 18.04 (Azure Kinect; 22.04 works with the workaround in the azure-acquire README).

A known-good Kinect v2 setup:

| Part | Qty | Price (Nov 2026) | Notes |
| --- | --- | --- | --- |
| Dell Pro Slim Plus (QBS1250), Intel Core Ultra 7 265, 32 GB, 2 TB SSD, **NVIDIA RTX A400 4 GB** | 1 | about $3,000 | Dell's public store sells this model only with built-in graphics ($2,644 for the closest configuration). Order it with the RTX A400 through Dell business sales, or buy the public configuration plus a low-profile RTX A400 (PNY VCNRTXA400-SB, about $245) and a 2 TB SSD and install them. Keyboard and mouse included |
| Dell Pro 24 Monitor, E2425HM ([dell.com](https://www.dell.com/en-us/shop/monitors/apd/dell-pro-24-monitor-e2425hm/e2425hm_monitor/-)) | 1 | $109.99 | Any monitor with a DisplayPort input works |
| Mini DisplayPort to DisplayPort cable, 6 ft ([Amazon](https://www.amazon.com/dp/B013PWQPFS)) | 1 | $10.45 | The RTX A400 has mini DisplayPort outputs. Plug the monitor into the graphics card, not the computer's other video ports |

## Lighting (optional)

Dim red light lets people work while mice are in their dark phase. Mice still see some red light, so use as little as is workable.

| Part | Qty | Price (Nov 2026) | Notes |
| --- | --- | --- | --- |
| LEPOWER metal gooseneck desk lamp, black, E26 ([Amazon](https://www.amazon.com/dp/B07WGS7JMR)) | 2 | $24.99 | Zip-tie the bases to the top of the cage |
| Amazon Basics A19 red LED bulb, 2-pack ([Amazon](https://www.amazon.com/dp/B07PYCNS7Z)) | 1 pack | $7.01 | Use LED, not incandescent: incandescent bulbs give off infrared near the camera's wavelength, which adds noise to the depth data |

## Tools and supplies

Buy once per lab.

| Part | Qty | Price (Nov 2026) | Notes |
| --- | --- | --- | --- |
| McMaster-Carr 4664A16 sanding roll assortment, 80/120/180 grit ([mcmaster.com](https://www.mcmaster.com/4664A16/)) | 1 | $119.72 | The 80 grit is used for the bucket |
| Krylon Industrial Acryli-Quik ultra-flat black spray paint, K01602A07 ([FullSource](https://www.fullsource.com/krylon-k01602a07/)) | 1 case of 6 | $68.99 | About one can per bucket |
| 80/20 6111 ball driver and L-wrench set, inch ([8020.net](https://8020.net/6111.html)) | 1 | $32.07 | Every hex size the cage uses |
| Eaton Tripp Lite TLP606B surge protector, 6 outlets ([Amazon](https://www.amazon.com/dp/B000UD4LIY)) | 1 per box | $17.49 | Computer, monitor, camera power supply and lamps |
| Black cable ties, 8 in, 100-pack ([Amazon](https://www.amazon.com/dp/B01018DC96)) | 1 | $7.89 | |

## Recommended spares

The cameras and the Kinect adapter are no longer made. Keep one spare of each per lab, so a failure doesn't stop recording.
