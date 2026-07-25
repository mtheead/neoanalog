# Offline simulation (M-PLAN gate)

Goal: prove the theoretical +3 dB MRC gain in software before any hardware purchase.

Planned structure:
- cvbs_gen.py: synthetic CVBS generator (test patterns + real DVR footage encoded to CVBS)
- channel.py: FM modulation + channel model (AWGN, two-ray multipath, phase offset between two virtual antennas)
- demod.py: software FM demodulator + sync separation
- mrc.py: coherent maximum ratio combiner across the two virtual antenna streams
- eval.py: SNR/SSIM evaluation, plots

Pass criterion: measured combining gain within 0.5 dB of theory across the tested SNR range.
