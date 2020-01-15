```python
for cur, _dirs, files in os.walk(dir_path):
  print(cur, _dirs, len(files))
```

```
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248 ['combined', 'results', 'ziyouda_results', 'back_results'] 0
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/combined [] 15
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results ['view0'] 0
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0 ['17', '4', '7', '15', '18', '5', '12', '20', '8', '19', '1', '23', '2', '16', '9', '14', '10', '21', '6', '13', '0', '3', '22', '11'] 0
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/17 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/4 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/7 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/15 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/18 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/5 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/12 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/20 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/8 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/19 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/1 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/23 [] 484
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/2 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/16 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/9 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/14 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/10 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/21 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/6 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/13 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/0 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/3 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/22 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/results/view0/11 [] 502
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/ziyouda_results [] 1
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results ['view0'] 0
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0 ['17', '4', '7', '15', '18', '5', '12', '20', '8', '19', '1', '23', '2', '16', '9', '14', '10', '21', '6', '13', '0', '3', '22', '11'] 0
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/17 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/4 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/7 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/15 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/18 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/5 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/12 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/20 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/8 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/19 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/1 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/23 [] 483
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/2 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/16 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/9 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/14 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/10 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/21 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/6 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/13 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/0 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/3 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/22 [] 501
/data/images/srv/ceph_fs/hmy_local_data/COLLATION_PHOTOS/251/R20191105-004/16980-16974-17248/back_results/view0/11 [] 501
```