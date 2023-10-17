We need to describe in detail, what kind of signals the M2M framework expects "to do its magic" (R, G, B, HS, VS, HB, VB). And we need to describe helper components that the M2M framework offers such as the framebuffer component that turns a frame buffer into vga signals and also MiSTer's helper components such as screen rotate and others, so that users of our framework know the toolkits of components that we are using (see also Galaga, ZXUno, etc.)


@TODO @TODO @TODO @TODO @TODO @TODO @TODO @TODO

@TODO @TODO @TODO @TODO @TODO @TODO @TODO @TODO

@TODO @TODO @TODO @TODO @TODO @TODO @TODO @TODO

On video_ce_o and video_ce_ovl_o: You have an important @TODO when porting a core:
* `video_ce_o`: You need to make sure that `video_ce_o` divides `clk_main_i` such that it
  transforms `clk_main_i` into the **pixel clock of the core** (means: the core's native
  output resolution pre-scandoubler)
* `video_ce_ovl_o`: Clock enable for the OSM overlay and for sampling the core's (retro)
  output in a way that it is displayed correctly on a "modern" analog input device:
  Make sure that `video_ce_ovl_o` transforms `clk_main_o` into the post-scandoubler pixel
  clock that is **valid for the target resolution specified by VGA_DX/VGA_DY (globals.vhd)**
* `video_retro15kHz_o`: '1', if the output from the core (post-scandoubler) is in the retro
  15 kHz analog RGB mode. Hint: Scandoubler off does not automatically mean retro 15 kHz on.

@TODO @TODO @TODO @TODO @TODO @TODO @TODO @TODO

@TODO @TODO @TODO @TODO @TODO @TODO @TODO @TODO

@TODO @TODO @TODO @TODO @TODO @TODO @TODO @TODO

@TODO: We should mention...

... what M2M does high level (the text block below which is copy/pasted from the C64 core might help

... the dynamic nature of the pipeline (we process "anything")

... how we do it (Avalon Scaler/ascal.vhd, HyperRAM, AV pipelines, QNICE's "graphic adaptor")

... that HDMI often looks better than VGA due to the beautiful polyphase filters in ascal.vhd (example C64)

... why at this moment dynamically configurable output resolutions (like at MiSTer) are a lot of work, but that this is on our roadmap

... DVI vs HDMI

@TODO @TODO @TODO @TODO @TODO @TODO @TODO @TODO

@TODO @TODO @TODO @TODO @TODO @TODO @TODO @TODO

### @TODO: This language is from the C64 core, needs to be adjusted

* HDMI: The core outputs 1280×720 pixels (720p) at 50 Hz and HDMI audio at
  a sampling rate of 48 kHz. This is supported by a vast majority of monitors
  and TVs. In case of compatibility problems, you can switch the HDMI video
  out to 60 Hz (without affecting the PAL core's internal 50 Hz), but this
  would lead to a slightly jerky experience when it comes to scrolling and
  other fast movements on the screen. The 4:3 aspect ratio of
  the C64's output is preserved during upscaling, so that even though 720p
  is a 16:9 picture, the C64 looks pixel perfect and authentic on HDMI.

* VGA: For a true retro feeling, we are providing a 4:3 image via the
  MEGA65's VGA port, so that you can connect real CRT monitors or older
  4:3 LCD/TFT displays. The resolution is 720x576 pixels and the frequency
  is 50.125 Hz in PAL mode. If your monitor supports this, you will
  experience silky smooth scrolling without any flickering and tearing.

* Retro 15 KHz RGB over VGA: This is for the ultimate retro experience:
  Connect an old Scart TV (for example using
  [this](https://ultimatemister.com/product/rgb-scart-cable/)
  cable) or an old RGB-capable monitor (by soldering your own cable)
  to MEGA65's VGA port.
