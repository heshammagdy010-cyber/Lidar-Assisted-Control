
- Wrapper.IN links **FFP**, **LDP**, and **ROSCO** with `ROSCO_FBFF.IN` (LAC=1).
- Core scripts: `optimization/RunTask2_Final.m`, `optimizeT_buffer.m`,
  and `utilities/calculateCostFunction.m`.
- Servo file: `servo/IEA-3p4-130-RWT_FBFF.dat` points to `controllers/DISCON.dll`
  and `controllers/Wrapper.IN`.
1) Open MATLAB in the project root.
2) Run:
   ```matlab
   cd optimization
   run('RunTask2_Final.m')
git add controllers/Wrapper.IN \
        controllers/FFP.IN controllers/LDP.IN controllers/ROSCO_FBFF.IN \
        servo/IEA-3p4-130-RWT_FBFF.dat \
        optimization/RunTask2_Final.m optimization/optimizeT_buffer.m \
        optimization/utilities/calculateCostFunction.m \
        .gitignore README_for_Dr.md
git commit -m "Task2: Wrapper + FFP/LDP + ROSCO_FBFF (LAC), T_buffer optimization, cost fn"
git remote add origin https://github.com/heshammagdy010-cyber/Lidar-Assisted-Control.git
git push -u origin main
git push -u origin main
cat >> README_for_Dr.md << 'EOF'
