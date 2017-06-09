The minimal cosmology object can be initialized like this (with Planck 2015 cosmology)
    
    from orphics.theory.cosmology import Cosmology
    cc = Cosmology(lmax=6000,pickling=True)
    theory = cc.theory

Pickling saves the `Cls` for that `lmax`. It will be remade every day.