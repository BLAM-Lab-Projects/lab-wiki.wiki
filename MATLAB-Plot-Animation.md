```matlab
% create VideoWriter object
v = VideoWriter('myvid.avi');
open(v);

% generate sample data
t = 0:0.1:4*pi;
a = sin(t);

% initialize the plot and set the axes
plot(t(1), a(1));
xlim([0, max(t)]);
ylim([min(a), max(a)]);
set(gca,'nextplot','replacechildren'); 

% incrementally plot the sine wave and write to video
for ii = 1:length(t)
   plot(t(1:ii), a(1:ii));
   frame = getframe;
   writeVideo(v,frame);
end

% clean up
close(v);
```

close(v);