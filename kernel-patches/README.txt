Kernel AospKSU camport (S20 FE r8q) - cambios para 4K60
Base: https://github.com/doubledashdot/kernel_samsung_sm8250 commit 84471d733126 (rama vanadium)
Aplicar:  git checkout 84471d73 && git am *.patch
Compilar: ./build.sh (Neutron clang, igual que AospKSU)

Añade 3 parametros de modulo (por defecto 0 = comportamiento original):
  /sys/module/cam_vfe_top_ver3/parameters/cam_ife_force_turbo
  /sys/module/cam_ife_csid_core/parameters/cam_csid_force_turbo
  /sys/module/cam_icp_hw_mgr/parameters/cam_icp_force_turbo
Con valor 1 fuerzan el reloj turbo de IFE/CSID/IPE-BPS.

Por Claude & juankyman22. Licencia GPL-2.0 (igual que el kernel).
