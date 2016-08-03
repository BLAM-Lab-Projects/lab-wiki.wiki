MATLAB deprecated the legacy interface, which some (much?) of the old code uses. This is an example using the session-based interface.

```{matlab}
devs = daq.getDevices;

% explore this obj
properties(devs);

% Assumes one device, probably devs.ID{n} for multi?
dev = devs.ID;

% create a session (daq id doesn't matter yet)
session = daq.createSession('ni');

% add three channels
addAnalogInputChannel(session, dev, [0 3 1], 'Voltage');

% Change sampling rate
session.Rate = 200; % Hz

% continuous reading
session.IsContinuous = true;

% Do something with the data
dosomething = @(src, event) plot(event.TimeStamps, event.Data);
listener = addlistener(session, 'DataAvailable', dosomething);

% background reading
startBackground(session);

% When done...
delete(listener);

stop(session);
delete(session);
```