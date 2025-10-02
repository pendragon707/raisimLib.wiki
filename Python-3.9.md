Если ваша cuda не подерживает python 3.8, можно создать conda env c python 3.9

```bash
conda create --name cms python=3.9
conda activate cms

pip install numpy==1.21.5
pip install opencv-python
pip install matplotlib>=3.6
pip install pandas>=1.5.3
pip install wandb
pip install fsspec
pip install "ruamel.yaml<0.18.0"

pip install --upgrade pybind11 

conda install pytorch==2.5.1 torchvision==0.20.1 torchaudio==2.5.1 pytorch-cuda=12.1 -c pytorch -c nvidia

pip install --upgrade setuptools wheel pip
pip install grpcio    


python setup.py develop     

cd raisimGymTorch/env/envs/rsg_a1_task 
python runner.py --name random --gpu 0 --exptid 1 --overwrite
```
