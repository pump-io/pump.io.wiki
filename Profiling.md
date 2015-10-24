#debian unstable 
see:http://www.brendangregg.com/FlameGraphs/cpuflamegraphs.html

   apt-get install linux-tools-3.16
   sudo apt-get install linux-tools-3.16
   perf record -F 99 -p <PID> -g -- sleep 30

 or if you have multiple pids:

   perf record -F 99 -p <PID1> -p <PID2> -g -- sleep 30

and then exercise your app.


