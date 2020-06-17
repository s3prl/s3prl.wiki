# ASR with PyTorch Kaldi
### Setup PyTorch-Kaldi
- Install [PyTorch-Kaldi](https://github.com/mravanelli/pytorch-kaldi#how-to-install)
- Use the following commands to install:
```bash
git clone https://github.com/mravanelli/pytorch-kaldi
cd pytorch-kaldi
pip install -r requirements.txt
```

### Setup Kaldi
- Since PyTorch-Kaldi loads data from the Kaldi directory, you need to first install Kaldi and run the s5 recipe.
- Follow the steps in [Extracting with Kaldi](https://github.com/andi611/Self-Supervised-Speech-Pretraining-and-Representation-Learning/wiki/Extracting-with-Kaldi).
- The PyTorch-Kaldi repo also has similar instructions for you to follow: [repo](https://github.com/mravanelli/pytorch-kaldi)

### Dump pytorch-kaldi files
- Dump the codes in [src/pytorch_kaldi](https://github.com/andi611/Self-Supervised-Speech-Pretraining-and-Representation-Learning/tree/master/src/pytorch_kaldi) to your installed `$PYTORCH-KALDI/`.
- The codes include the implemented "pre-trained model loader" for PyTorch-Kaldi (the DNN part of hybrid DNN/HMM), and config files to run experiments.

### Setting PYTHONPATH
- Since the S3PRL project is not yet made into an installable Python package, we have to set a global path in order to use it with the Pytorch-Kaldi toolkit.
- Open the file `~/.bashrc` in your text editor – e.g. `subl ~/.bashrc`;
- Add the following line to the end:
```bash
export PYTHONPATH=/your_abs_path/Self-Supervised-Speech-Pretraining-and-Representation-Learning
```
*Make sure you change it to your own path.*
- Restart your terminal application to read in the new settings, and type this to check if everything is working: `echo $PYTHONPATH`
- Now in the `pytorch-kaldi` directory, we can do the following:
```python
from transformer.model import TransformerConfig, TransformerModel
```

### Running experiment
- Read the settings of config files in [`cfg/*.cfg`](https://github.com/andi611/Self-Supervised-Speech-Pretraining-and-Representation-Learning/tree/master/src/pytorch_kaldi/cfg), you need to change all the data path to your own.
- Run the experiment using the following command:
```bash
# Extract speech representation for ASR, LibriSpeech
python run_exp.py cfg/libri_transformer_liGRU_fmllr.cfg
# Fine-tune with liGRU for ASR, LibriSpeech
python run_exp.py cfg/libri_transformer_liGRU_fmllr_ft.cfg
# Fine-tune with MLP for ASR, LibriSpeech
python run_exp.py cfg/libri_transformer_fmllr_ft.cfg

# Extract speech representation for ASR, TIMIT
python run_exp.py cfg/timit_transformer_liGRU_fmllr.cfg
# Fine-tune with MLP for ASR, TIMIT
python run_exp.py cfg/timit_transformer_fmllr_ft.cfg
```

The above results are obtained without adding a lattice rescoring (i.e., using only the tgsmall graph). You can improve the performance on *LibriSpeech* by adding lattice rescoring in this way (run it from the `kaldi/egs/librispeech/s5/` folder of kaldi):
- This script is also provided in our repo: [src/kaldi_egs_librispeech_s5/decode.sh](https://github.com/andi611/Self-Supervised-Speech-Pretraining-and-Representation-Learning/tree/master/src/kaldi_egs_librispeech_s5/decode.sh).
- You need to change the path to your own.
```bash
#!/bin/bash
data_dir=/media/andi611/1TBSSD/kaldi/egs/librispeech/s5/data
dec_dir=/media/andi611/1TBSSD/pytorch-kaldi/exp/libri_liGRU_fmllr/decode_test_clean_out_dnn1
out_dir=/media/andi611/1TBSSD/pytorch-kaldi/exp/libri_liGRU_fmllr

steps/lmrescore_const_arpa.sh  $data_dir/lang_test_{tgsmall,fglarge} \
          $data_dir/test_clean $dec_dir $out_dir/decode_test_clean_fglarge   || exit 1;
```

### Get rescored WER
- We provide python scripts to retrieve the lowest WER after rescoring: [src/kaldi_egs_librispeech_s5/find_lowest_wer.py](https://github.com/andi611/Self-Supervised-Speech-Pretraining-and-Representation-Learning/blob/master/src/pytorch_kaldi/find_lowest_wer.py)
- Run it from the PyTorch-Kaldi directory:
```bash
python find_lowest_wer.py exp/libri_liGRU_fmllr
```