## pH (Acidity) Monitoring

In many cases it is desirable to monitor pH in the culture medium, or to use feedback to control it. The main reason for this are (i) pH impacts considerably growth as well as metabolic routes being used by a growing or stationary organism, and (ii) industrially, it is sometimes very advantageous to have organisms that can ferment at low pH or high pH, for instance lower than 4.0, as it provides a natural means to reduce the risk of microbial contamination and because some of the valuable molecules produced by fermentation are organic acids or bases  such as lactic acid, and therefore their overproduction requires an engineered organism able to sustain harsher pH conditions. Therefore, the ability of our ministat design to control the pH over the range 1-10 will enable us to construct and run evolution experiments aimed at evolving designer strains adapted to these conditions. 

Electronic immersion pH probes are available, but are delicate, rather bulky for small culture tubes, and expensive. An alternative based on optical sensing of indicator dyes (pH optrode) is preferable.

### effluent pH sensing

Although real-time _in situ_ measurement (discussed further below) is ideal, periodic sampling of the effluent can be a lower-cost alternative. In most growth applications, small amounts of media will be added on a regular basis, and a corresponding amount of effluent will be removed in order to maintain constant volume in the growth chamber. Depending on the experiment, some effluent may be retained for microbial analysis; the idea here is to regularly divert some of the effluent to a pH measurement system. A cost advantage of this approach is that a single pH measurement device can be shared among all active sample chambers.

#### Pyranine sensor initial tests

We are investigating sensing system based on the fluorescent dye pyranine (known by many different names, including HTPS and Drug & Cosmetic Green #8). This is available very inexpensively in ~80% purity as a commercial pigment. I have seen small quantities offered on line to hobby/artisan soapmakers.

Pyranine serves as a pH sensor by comparing the fluorescent response (at approx 515nm) at two different excitation wavelengths (e.g. 405nm and 450nm). If the excitation intensity is stable, the pH can be computed from the ratio of the two fluorescence measurements. [This 2001 paper by Aguedo et al](http://femsle.oxfordjournals.org/content/200/2/185) describes calibration and use of this system in a particular experiment.

[[https://raw.githubusercontent.com/hivebio/ministat-1/master/Docs/Images/pHPyranine.png | height=600px]]

In my experiment I used two LEDs: VCC VAOL-5GUV0T4, 405nm, and VAOL-5LSBY4, 470nm, purchased from Digikey.

[[https://raw.githubusercontent.com/hivebio/ministat-1/master/Docs/Images/LEDs405-470.png | height=400px]]

There could be interference from the fact that the 470nm LED emission spreads out to the 515nm detection wavelength. Therefore I acquired a 480nm short-pass interference filter from [Omega Optical's "overstock" store on ebay](http://stores.ebay.com/OmegaFiltersEbuyer2) and placed it in front of the LEDs. I also acquired a 10nm FWHM bandpass filter centered on 510nm, from the same source, for placement in front of the photodiode.

I did an initial test with the LEDs projecting through a test tube approx 13mm OD towards the photodiode. I modulated the LEDs, illuminating them alternately, and looked at the photodiode signal on an oscilloscope. This picture compares the response with household vinegar (acid) and sodium bicarbonate (base). Exact pH values are unknown; plausible values are pH 2.4 (vinegar) and pH 8.4 (NaHCO3).

[[https://raw.githubusercontent.com/hivebio/ministat-1/master/Docs/Images/two-led-signal.jpg | height=300px]]

[This short video](https://raw.githubusercontent.com/hivebio/ministat-1/master/Docs/Images/two-leds.mp4) shows the alternating illumination (at a slowed-down rate).

#### Pyranine sensor practical implementation

While the initial tests show proof-of-concept, we need to come up with a practical way to utilize this sensing scheme.

One proposal is to prepare a pyranine-loaded gel, by dissolving the dye in a hot agar solution and pouring out a 1mm or thinner gel layer into a petri dish. Probably a large number of gel plates would be prepared in advance. In use, a drop of effluent liquid will be dropped onto the gel, forming a patch a few mm in diameter. The LEDs can project through the resulting patch towards a fluorescence-detecting photodiode on the underside. Alternatively, a reflective system operating only from the underside might work.

Each sample would be dropped on a fresh region of the agar plate. Calibration tests, using drops of calibrated pH buffer solutions, can be interspersed with effluent samples.

This approach may be particularly suited to our lab, because we have access to an [OT.one](http://opentrons.com/). However an alternative automation system for unattended sampling and sensing could be constructed.

### pH indicator paper optrode _in situ_
Some commercial products are available in this field, e.g. from [Ocean Optics](http://oceanoptics.com/product/reflect-ph-kit/).

[This paper Zhu1992](http://link.springer.com/article/10.1007%2FBF00321687#page-1) reports that Merck non-bleeding indicator strips survive autoclaving and can be read effectively with an LED reflectance probe. The paper describes an insertion probe designed to be installed through the wall of a fermentation chamber, which presents a strip of Merck paper to the medium and reads it with fiber optics.

[[https://raw.githubusercontent.com/hivebio/ministat-1/master/Docs/Images/Optrode_Zhu_1992.jpg | height=400px]]

Although the concept presented by Zhu et al. is very attractive, in the context of the ministat it suffers from some limitations:
* Zhu's design is rather bulky (see scale on reproduced drawing)
* the optprobe is installed through the wall of the fermentation chamber, which means that every chamber in a multiplexed system will need to be fitted with one probe each in such a way as to guarantee a non-leaky fit
* the split glass optic fiber is a rather expensive component of the optrode design, and may prohibitive given our constraints on multiplexed, cheap design.  

Instead, we have developed an alternative concept for an optrode building on the design of Zhu et al. We intend to replace the bifurcated glass optic fiber with two cheaper straight segments of autoclavable glass optic fiber 

#### Sensing strip

[[https://raw.githubusercontent.com/hivebio/ministat-1/master/Docs/Images/pHstrips.jpg | height=200px]]

**Note: the method described in the paragraph below did not work** because the non-neutral epoxy adhesive immediately reacted with the pH-sensing dye and established a permanent color. Oh well.

Instead of making an insertion probe, we will try gluing an [EMD-Millipore 109535](https://www.emdmillipore.com/US/en/product/pH-indicator-strips--pH-0---14--Universal-indicator,MDA_CHEM-109535#overview) 0-14.0 pH-strip to the inside of the culture tube with [Loctite M-31CL](http://www.rshughes.com/p/Loctite-Hysol-M-31CL-Clear-Two-Part-Epoxy-Adhesive-Clear-50-Ml-Dual-Cartridge-Shore-Hardness-80-To-90-Shore-D-Tensile-Strength-8000-Psi/079340_30673/) epoxy and reading through the glass. Henkel Loctite Tech Service has confirmed (Case #: 00202542) that M-31CL is comparable to the "LV" material tested in [this report](http://www.henkelna.com/us/content_data/99736_Engineering_Adhesives_for_Repeated_Sterilization.pdf) and found serviceable in repeated autoclaving.

There are narrower-range nonbleeding pH strips available, which we may try if the resolution of the 0-14 strips seems inadequate.

#### Optical system
Experimentation will be required to determine the best wavelengths and optical geometry for sensing indicator strip color through the glass tube.

A modulated-LED approach similar to the turbidity sensor may be appropriate.

I'm not sure whether the pH strips are on a white paper substrate (in which case they will reflect directly) or whether they are transparent (in which case a piece of cellulose acetate filter paper can probably serve as a backup sheet). The Zhu paper cited above used a Teflon membrane backup, but that would be hard to glue in place.

### Components

Tested components

 item | mfr P/N  |   |  |
 --- | --- |--- | ---
Pyranine dye powder | D&C Green #8 Powder, 1 oz | [From Nature with Love](http://www.fromnaturewithlove.com/soap/product.asp?product_id=FDCGREEN8) | $19.45
405nm LED | VCC VAOL-5GUV0T4 | [Digikey VAOL-5GUV0T4](http://www.digikey.com/product-detail/en/VAOL-5GUV0T4/VAOL-5GUV0T4-ND/4515708) | $0.96 ea 
470nm LED | VCC VAOL-5LSBY4 | [Digikey VAOL-5LSBY4](http://www.digikey.com/product-detail/en/VAOL-5LSBY4/VAOL-5LSBY4-ND/4515716) | $0.59 ea 
Lensed photodiode 5mm | Osram SFH213 | [Digikey 475-1077](http://www.digikey.com/product-detail/en/SFH%20213/475-1077-ND/607286) | $0.55 ea 
480nm short-pass optical filter | Omega Optical 480 Short Pass for Epoxy Cure 24.5mm dia | [Omega overrun ebay store](http://stores.ebay.com/BJOMEJAG-EBUYER-STORE): [Item](http://www.ebay.com/itm/311368018033) | $24.50 ea 
510nm band-pass optical filter | Omega Optical 510DF10 11.5mm dia | [Omega overrun ebay store](http://stores.ebay.com/BJOMEJAG-EBUYER-STORE): [Item](http://www.ebay.com/itm/311476846533) | $16.50 ea 

Other components (most of these we have a few parts on hand)

 item | mfr P/N  |   |  |
 --- | --- |--- | ---
pH test strips 0-14 | EMD Millipore ColorpHast-9590-3, pkg 100 strips | [Sci. Equip. of Houston ColorpHast-9590-3](http://www.amazon.com/SEOH-ColorpHast-9590-3-Test-Strips/dp/B00THQIEA6/ref=sr_1_1?ie=UTF8&qid=1454968823&sr=8-1&keywords=ColorpHast+9590-3) | $15.95 pk
Autoclavable epoxy | Loctite Hysol M-31CL 50mL dual cartridge | [R.S. Hughes M31-CL](http://www.rshughes.com/p/Loctite-Hysol-M-31CL-30673-Clear-Two-Part-Medical-Device-Adhesive-Clear-50-Ml-Dual-Cartridge-Shore-Hardness-80-To-90-Shore-D-Tensile-Strength-8000-Psi/079340_30673/) | $16.71 ea
