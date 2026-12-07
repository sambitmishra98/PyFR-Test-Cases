# Cylinder at Re = 3900 with online load balancing

Code: https://github.com/sambitmishra98/PyFR/tree/feature/online-relocate-plugins-enhanced2 (commit 246fa612)

- `cylinder-re3900.pyfrm.xz`: mesh (150,000 hexahedra, 6,000 pyramids, 196,594 tetrahedra)
- `rk4.ini`: fixed time step
- `rk45.ini`: adaptive time step, 100 load balancing steps

```
unxz cylinder-re3900.pyfrm.xz
mpiexec -n 5 pyfr run -b cuda cylinder-re3900.pyfrm rk4.ini
```

Set `compute-ranklist` to match the number of ranks. Ranks may use different backends. The `[partition]` options are read in `pyfr/partitioners/online/base.py`.
