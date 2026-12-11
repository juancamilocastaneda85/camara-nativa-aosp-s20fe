Kernel AospKSU camport exp4 (S20 FE r8q) - 4K60 + reloj del ISP que gasta menos
================================================================================
ES

Base: https://github.com/doubledashdot/kernel_samsung_sm8250
      rama vanadium, commit 375529a3 (release r8q-20261206)

Aplicar:
  git clone -b vanadium https://github.com/doubledashdot/kernel_samsung_sm8250
  cd kernel_samsung_sm8250 && git checkout 375529a3
  git am /ruta/a/kernel-patches/*.patch

Compilar: ./build.sh (el de AospKSU; incluye KernelSU).
  El zip publicado se compilo con clang 20 (LLVM de Ubuntu) en lugar de
  Neutron clang; con Neutron tambien compila. Salida: aospksu-<fecha>-<commit>-r8q.zip
  Version resultante: 4.19.325-...-vanadium/5a326ba5

Parches:
  0001  IFE/CSID: parametro para forzar el reloj turbo (cam_ife_force_turbo,
        cam_csid_force_turbo)
  0002  IPE/BPS: parametro para forzar el reloj turbo (cam_icp_force_turbo)
  0003  modo 2 (automatico) en los tres parametros
  0004  modo 2 del IFE: piso de reloj + turbo si el CSID se desborda

Parametros (/sys/module/<modulo>/parameters/):
  cam_vfe_top_ver3:   cam_ife_force_turbo, cam_ife_floor, cam_ife_turbo_min
  cam_ife_csid_core:  cam_csid_force_turbo, cam_csid_turbo_min
  cam_icp_hw_mgr:     cam_icp_force_turbo, cam_icp_turbo_min

  *_force_turbo = 0  comportamiento original (reloj que pide CamX)
                = 1  siempre turbo (720 MHz en el IFE) - como el kernel exp2
                = 2  automatico (lo que pone el modulo v3.8.2):
                     - IFE a un piso de cam_ife_floor (Hz, por defecto 475000000;
                       niveles del SM8250: 350/475/576/720 MHz)
                     - al primer "IPP fifo over flow" del CSID, el IFE sube a
                       turbo hasta que la camara este cerrada mas de 5 s
                     - IPE/BPS: turbo solo si CamX pide >= cam_icp_turbo_min
  Nota: CamX pide siempre 350 MHz al IFE, incluso cuando se desborda; por eso
  el modo 2 usa un piso y no lo que pide CamX. Con 0 la camara no abre en 4K60.

Probado: 1080p30, 4K60 y GCam con el modo 2 a 475 MHz, sin desbordes.

--------------------------------------------------------------------------------
EN

Base: https://github.com/doubledashdot/kernel_samsung_sm8250
      branch vanadium, commit 375529a3 (release r8q-20261206)

Apply:
  git clone -b vanadium https://github.com/doubledashdot/kernel_samsung_sm8250
  cd kernel_samsung_sm8250 && git checkout 375529a3
  git am /path/to/kernel-patches/*.patch

Build: ./build.sh (AospKSU's script; includes KernelSU).
  The published zip was built with clang 20 (Ubuntu LLVM) instead of Neutron
  clang; it also builds with Neutron. Output: aospksu-<date>-<commit>-r8q.zip
  Resulting version: 4.19.325-...-vanadium/5a326ba5

Patches:
  0001  IFE/CSID: parameter to force the turbo clock (cam_ife_force_turbo,
        cam_csid_force_turbo)
  0002  IPE/BPS: parameter to force the turbo clock (cam_icp_force_turbo)
  0003  mode 2 (automatic) for the three parameters
  0004  IFE mode 2: clock floor + turbo when the CSID overflows

  *_force_turbo = 0  original behaviour (clock requested by CamX)
                = 1  always turbo (720 MHz on the IFE) - like kernel exp2
                = 2  automatic (set by module v3.8.2):
                     - IFE at a floor of cam_ife_floor (Hz, default 475000000;
                       SM8250 levels: 350/475/576/720 MHz)
                     - on the first CSID "IPP fifo over flow", the IFE goes to
                       turbo until the camera has been closed for more than 5 s
                     - IPE/BPS: turbo only if CamX asks >= cam_icp_turbo_min
  Note: CamX always asks the IFE for 350 MHz, even while it overflows; that is
  why mode 2 uses a floor instead of the requested clock. With 0, 4K60 fails.

Tested: 1080p30, 4K60 and GCam with mode 2 at 475 MHz, no overflows.

By Claude & juankyman22. License GPL-2.0 (same as the kernel).
