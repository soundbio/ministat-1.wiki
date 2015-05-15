## pH (Acidity) Monitoring

In many cases it is desirable to monitor pH in the culture medium, or to use feedback to control it.

Electronic immersion pH probes are available, but are delicate, rather bulky for small culture tubes, and expensive. An alternative based on optical sensing of indicator dyes (pH optrode) is preferable.

### pH indicator paper optrode

[This paper Zhu1992](http://link.springer.com/article/10.1007%2FBF00321687#page-1) reports that Merck non-bleeding indicator strips survive autoclaving and can be read effectively with an LED reflectance probe. The paper describes an insertion probe designed to be installed through the wall of a fermentation chamber, which presents a strip of Merck paper to the medium and reads it with fiber optics.

[[https://raw.githubusercontent.com/hivebio/ministat-1/master/Docs/Images/Optrode_Zhu_1992.jpg | height=400px]]

#### Sensing strip

[[https://raw.githubusercontent.com/hivebio/ministat-1/master/Docs/Images/pHstrips.jpg | height=200px]]

Instead of making an insertion probe, we will try gluing an [EMD-Millipore 109533](http://www.emdmillipore.com/US/en/product/pH-indicator-strips--pH-5.0---10.0,MDA_CHEM-1095330001) 5.0-10.0 pH-strip to the inside of the culture tube with [Loctite M-31CL](http://www.rshughes.com/p/Loctite-Hysol-M-31CL-Clear-Two-Part-Epoxy-Adhesive-Clear-50-Ml-Dual-Cartridge-Shore-Hardness-80-To-90-Shore-D-Tensile-Strength-8000-Psi/079340_30673/) epoxy and reading through the glass. I am guessing that the M-31CL is the same material tested in [this report](http://www.henkelna.com/us/content_data/99736_Engineering_Adhesives_for_Repeated_Sterilization.pdf) and found serviceable in repeated autoclaving. (Inquiry to Loctite has been sent.)

There is a wider-range [0.0-14.0 pH strip](https://www.emdmillipore.com/US/en/product/pH-indicator-strips--pH-0---14--Universal-indicator,MDA_CHEM-109535#overview) available, but we are thinking that using a narrower range dye set may give better resolution. 

#### Optical system
Experimentation will be required to determine the best wavelengths and optical geometry for sensing indicator strip color through the glass tube.

A modulated-LED approach similar to the turbidity sensor may be appropriate.

I'm not sure whether the pH strips are on a white paper substrate (in which case they will reflect directly) or whether they are transparent (in which case a piece of cellulose acetate filter paper can probably serve as a backup sheet). The Zhu paper cited above used a Teflon membrane backup, but that would be hard to glue in place.