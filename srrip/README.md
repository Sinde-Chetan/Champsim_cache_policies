## Downloading and Configuring Traces

The ChampSim simulations require four trace files, the same ones used in Weeks 9 and 10:

- `603.bwaves_s-891B.champsimtrace.xz`
- `605.mcf_s-994B.champsimtrace.xz`
- `602.gcc_s-2226B.champsimtrace.xz`
- `soplex_66B.trace.xz`

### Step 1: Download the Traces

On the university lab machines, the traces are already available at:

```bash
/opt/CS231_Traces
```

If you are using your own machine, download all four trace files into a single directory from either of the following sources:

- [Google Drive – CS231 Traces](https://drive.google.com/drive/folders/1MZnn0J9gbPvjEUzumMlLouagoTv1Ou2Y?usp=sharing)
- [DPC-3 ChampSim Traces](https://dpc3.compas.cs.stonybrook.edu/champsim-traces/speccpu/)

### Step 2: Configure the Trace Directory

Set the `CS231_TRACE_DIR` environment variable to point to the directory containing the downloaded traces.

Run the following command in every new terminal:

```bash
export CS231_TRACE_DIR=/path/to/your/trace/folder
```

Alternatively, add the export command to your `~/.bashrc` file to make it persistent across terminal sessions:

```bash
echo 'export CS231_TRACE_DIR=/path/to/your/trace/folder' >> ~/.bashrc
source ~/.bashrc
```

Replace `/path/to/your/trace/folder` with the actual directory containing your trace files.

### Step 3: Verify the Trace Files

Check that the environment variable is configured correctly and all four trace files are present:

```bash
ls $CS231_TRACE_DIR
```

Expected output:

```text
602.gcc_s-2226B.champsimtrace.xz
605.mcf_s-994B.champsimtrace.xz
603.bwaves_s-891B.champsimtrace.xz
soplex_66B.trace.xz
```

**Note:** The trace files are not included in this repository due to their large size. Each user must download them separately and configure the trace directory before running simulations.
