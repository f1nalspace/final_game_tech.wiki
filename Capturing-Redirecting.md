### Table of Contents

- [Capturing the output](#section_category_process_streams_capture)
- [Redirecting into a callback](#section_category_process_streams_callback)
- [Pumping while the child runs](#section_category_process_streams_pump)
- [Feeding the standard-input](#section_category_process_streams_input)

The standard streams of a child can be captured into a buffer, pushed into a callback, or both. The same context also feeds the standard-input of the child.

# <a name="section_category_process_streams_capture"></a> Capturing the output

[fplProcessContext::captureFlags](fplProcessContext-Struct-Reference#a58365b0e7dc2b2677071f82921155f92) decides which stream goes where. The preset values cover the usual cases:

- [fplProcessCaptureFlags_CaptureOutput](Process-functions#gga3d525167e125d704e1704a6deef4ebefa58666ae1b18019ee79ada9d82c7262f9) captures the standard-output into [fplProcessResult::output](fplProcessResult-Struct-Reference#a7819bef1c7092547dd9414367b7833a5).
- [fplProcessCaptureFlags_CaptureError](Process-functions#gga3d525167e125d704e1704a6deef4ebefafc558014e54617129e2ed1df954bb73f) captures the standard-error into [fplProcessResult::error](fplProcessResult-Struct-Reference#a1a487c4f23352bedb8ea6b7df4b2bf61).
- [fplProcessCaptureFlags_CaptureSeparate](Process-functions#gga3d525167e125d704e1704a6deef4ebefaaaf4bb42f72e5e2edfc5c96129cdcaf4) captures both streams into their own buffer.
- [fplProcessCaptureFlags_CaptureBoth](Process-functions#gga3d525167e125d704e1704a6deef4ebefa51298e32d2aba249a2d60274d013b857) captures both streams merged into [fplProcessResult::output](fplProcessResult-Struct-Reference#a7819bef1c7092547dd9414367b7833a5), exactly the way "2&gt;&amp;1" does it.

```c
 context = ;
context. = "myprogram";
context. = ;
context. = ;

 handle = ;
 result = ;
if ((&context, &handle, &result)) {
    ("the program has written %zu characters:\n%s", result.., result..);
}
(&result);
(&handle);
```

The captured text is always null-terminated and [fplProcessBuffer::len](fplProcessBuffer-Struct-Reference#a558af8a2c9282fc7fb72ebcd027d7d14) is its length without that terminator.

[fplProcessContext::maxCaptureSize](fplProcessContext-Struct-Reference#a1cc1c4f2051b9487fc45e03fa33b3b4a) limits how much is kept per buffer. Everything beyond it is read and thrown away - the child never blocks because of it - and [fplProcessResult::isTruncated](fplProcessResult-Struct-Reference#a722d0e3d3833d466ce9fcae2c3268788) says that it happened.

> **Note:** With separate streams only the order
> 
> **inside**
> one stream is guaranteed, not the order between both. When one text in the correct chronological order is needed, use the merged mode.

When the child is an FPL program itself, its own log output is part of the captured text, because the default log writer writes to the standard-output.

# <a name="section_category_process_streams_callback"></a> Redirecting into a callback

A callback receives the text while the child is still running, which is what a live log view needs. It can be used instead of the buffers or in addition to them.

```c
// The macro writes the whole prototype, so a change of the signature never breaks the callback
static (OnProcessOutput) {
    const char *streamName = (stream == ) ? "error" : "output";
    ("[%s] %s\n", streamName, text);
}

 context = ;
context. = "myprogram";
context. = ;
context. = OnProcessOutput;
context. =  | ;
```

The text passed to the callback is always null-terminated, so it can be used as a string directly.

With [fplProcessFlags_LineBuffered](Process-functions#gga8e53070a817e98f76c346e438c418dfba2994a1848de6582503c395699f3464d0) the callback gets complete lines without their line ending, and a "\\r\\n" is normalized to a "\\n". Without the flag it gets the raw chunks as they arrive.

> **Note:** [fplProcessFlags_LineBuffered](Process-functions#gga8e53070a817e98f76c346e438c418dfba2994a1848de6582503c395699f3464d0)
> affects the callback only. A captured buffer is collected text, splitting it into lines has no meaning there.

[fplProcessContext::maxCaptureSize](fplProcessContext-Struct-Reference#a1cc1c4f2051b9487fc45e03fa33b3b4a)
> limits the buffers only, the callback always gets everything.

The callback is called from the thread that waits or pumps, never from a thread of its own.

# <a name="section_category_process_streams_pump"></a> Pumping while the child runs

A redirected stream has to be drained while the child is running. A program that waits first and reads afterwards deadlocks as soon as the child has filled the pipe buffer of the operating system.

[fplProcessWait()](Process-functions#ga1871c781bfa323e58238e85d131340e7) does this on its own. When the own program does not want to block, [fplProcessUpdate()](Process-functions#ga018b40b4d4d3e509ee96e1c45534f48b) moves whatever is there right now and returns without blocking.

```c
while ((&handle)) {
    (&handle);
    // ... do something else here
}
// The last chunks arrive with the final wait
 result = ;
(&handle, , &result);
```

# <a name="section_category_process_streams_input"></a> Feeding the standard-input

[fplProcessContext::inputMode](fplProcessContext-Struct-Reference#af650c4f5c12259d33106a3b4c1900b9b) says where the standard-input of the child comes from:

- [fplProcessInputMode_Inherit](Process-functions#gga3896b8ad8c70f9ebc374031c5d108a46a9731ebcc13a39483a3a69d1a23e8ef12) is the default, the child reads the standard-input of the own process.
- [fplProcessInputMode_None](Process-functions#gga3896b8ad8c70f9ebc374031c5d108a46a9d03796f8695f1cc6039f27e5d9392db) gives the child an immediate end-of-file, so an interactive child cannot block waiting for input that never comes.
- [fplProcessInputMode_Text](Process-functions#gga3896b8ad8c70f9ebc374031c5d108a46a8649e07fc93bb3e12fc71676ca117ecb) writes [fplProcessContext::inputText](fplProcessContext-Struct-Reference#a2fe849a7c7668ba3b269873f592a6eb5) and closes the standard-input afterwards.
- [fplProcessInputMode_Callback](Process-functions#gga3896b8ad8c70f9ebc374031c5d108a46a33e22555140e5b78d723b378bcb9a347) pulls the text in chunks from [fplProcessContext::inputCallback](fplProcessContext-Struct-Reference#a7fe73f49e7c5db17c86fae587f0854f9) until it returns zero.
- [fplProcessInputMode_Stream](Process-functions#gga3896b8ad8c70f9ebc374031c5d108a46acd4d470303ac7a7fc4ffadcefbe6db46) keeps the standard-input open for [fplProcessWriteInput()](Process-functions#ga6b59d78ce84b76c5942d259f84368435).

```c
 context = ;
context. = "myprogram";
context. = ;
context. = ;
context. = "first line\nsecond line\n";
context. = ;
```

The stream mode is the interactive one. Here the own program decides when something is written and when the child sees the end of the input:

```c
 context = ;
context. = "myprogram";
context. = ;
context. = ;

 handle = ;
 startResult = ;
if ((&context, &handle, &startResult)) {
    (&handle, "some text\n", 0);
    // Without this close a child that reads until the end-of-file would wait forever
    (&handle);

     waitResult = ;
    (&handle, , &waitResult);
    (&waitResult);
}
(&startResult);
(&handle);
```

> **Note:** Writing into the standard-input of a child that has exited already is a normal end, not an error. On POSIX, FPL sets SIGPIPE to be ignored for that when the disposition is still the default one, so such a write cannot kill the own process. A disposition that was set by the application itself is never overwritten.
