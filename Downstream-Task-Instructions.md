## Task 1 - Training and Testing of the Phone Classification Task
Run the following command to train a phone classifier:
```bash
# using spectrogram as baseline
python3 runner_mockingjay.py --train_phone
# using mockingjay representations
python3 runner_mockingjay.py --train_phone --run_mockingjay
# fine-tune the mockingjay model on downstream tasks
python3 runner_mockingjay.py --train_phone --run_mockingjay --fine_tune
# using apc representations
python3 runner_mockingjay.py --train_phone --run_apc
```
Run the following command to test representations using the phone classifier:
```bash
# testing spectrogram as baseline
python3 runner_mockingjay.py --test_phone
# testing mockingjay representations
python3 runner_mockingjay.py --test_phone --run_mockingjay
# testing the fine-tuned mockingjay model on downstream tasks
python3 runner_mockingjay.py --test_phone --run_mockingjay --fine_tune
# testing apc representations
python3 runner_mockingjay.py --test_phone --run_apc
```

## Task 2 - Training and Testing of the Sentimental Classification Task
Run the following command to train a sentiment classifier:
```bash
# using spectrogram as baseline
python3 runner_mockingjay.py --train_sentiment
# using mockingjay representations
python3 runner_mockingjay.py --train_sentiment --run_mockingjay
# fine-tune the mockingjay model on downstream tasks
python3 runner_mockingjay.py --train_sentiment --run_mockingjay --fine_tune
# using apc representations
python3 runner_mockingjay.py --train_sentiment --run_apc
```
Run the following command to test representations using the phone classifier:
```bash
# testing spectrogram as baseline
python3 runner_mockingjay.py --test_sentiment
# testing mockingjay representations
python3 runner_mockingjay.py --test_sentiment --run_mockingjay
# testing the fine-tuned mockingjay model on downstream tasks
python3 runner_mockingjay.py --test_sentiment --run_mockingjay --fine_tune
# testing apc representations
python3 runner_mockingjay.py --test_sentiment --run_apc
```

## Task 3 - Training and Testing of the Speaker Verification Task
Run the following command to train a sentiment classifier:
```bash
# using spectrogram as baseline
python3 runner_mockingjay.py --train_speaker
# using mockingjay representations
python3 runner_mockingjay.py --train_speaker --run_mockingjay
# fine-tune the mockingjay model on downstream tasks
python3 runner_mockingjay.py --train_speaker --run_mockingjay --fine_tune
# using apc representations
python3 runner_mockingjay.py --train_speaker --run_apc
```
Run the following command to test representations using the phone classifier:
```bash
# testing spectrogram as baseline
python3 runner_mockingjay.py --test_speaker
# testing mockingjay representations
python3 runner_mockingjay.py --test_speaker --run_mockingjay
# testing the fine-tuned mockingjay model on downstream tasks
python3 runner_mockingjay.py --test_speaker --run_mockingjay --fine_tune
# testing apc representations
python3 runner_mockingjay.py --test_speaker --run_apc
```
### Note that the arguments ```--ckpdir --ckptY --dckpt --apc_path``` needs to be set correctly for the above command to run properly.