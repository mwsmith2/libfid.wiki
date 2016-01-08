Roadmap v1.0.0
===

### Improvements
- cruncher class
    - handles multiple FID datasets
    - multithreading
- optional gpu FFT's
- consolidate utility functions
- rethink math functions (they make a few too many assumptions now)
- separate each class
- FidFactory class
    - move sim params inside
    - multithreading
- drop python wrapper as a separate project

### Changelog (from v0.6.1)
- removed from utils
    - ideal_fid -> use FidFactory::IdealFid
    - draw_graph(FID, filename, title) -> use FID::SavePlot(filename, title)
    - save_fid_file(filename) -> use FID::SaveData(filename)
    - draw_fid_time_fit(FID, filename, title) -> use FID::SaveTimeFit(filename, title)
    - draw_fid_freq_fit(FID, filename, title) -> use FID::SaveFreqFit(filename, title)
    - draw_fid_time_res(FID, filename, title) -> use FID::SaveTimeRes(filename, title)
    - draw_fid_freq_res(FID, filename, title) -> use FID::SaveFreqRes(filename, title)

