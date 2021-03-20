```c++
#include <iostream>

#include <vector>
#include "net.h"
#include "datareader.h"  // DataReaderFromStdio

namespace ncnn_M {

class ParamDictPrivate
{
public:
    struct
    {
        // 0 = null
        // 1 = int/float
        // 2 = int
        // 3 = float
        // 4 = array of int/float
        // 5 = array of int
        // 6 = array of float
        int type;
        union
        {
            int i;
            float f;
        };
        ncnn::Mat v;
    } params[NCNN_MAX_PARAM_COUNT];
};

// 直接搬运ncnn的这个类，因为不晓得让friend对ncnn::Net继承类生效的问题
class ParamDict
{
public:
    // empty
    ParamDict();

    virtual ~ParamDict();

    // copy
    ParamDict(const ParamDict&);

    // assign
    ParamDict& operator=(const ParamDict&);

    // get type
    int type(int id) const;

    // get int
    int get(int id, int def) const;
    // get float
    float get(int id, float def) const;
    // get array
    ncnn::Mat get(int id, const ncnn::Mat& def) const;

    // set int
    void set(int id, int i);
    // set float
    void set(int id, float f);
    // set array
    void set(int id, const ncnn::Mat& v);

protected:
    friend class Net;

    void clear();

    int load_param(const ncnn::DataReader& dr);
    int load_param_bin(const ncnn::DataReader& dr);

private:
    ParamDictPrivate* const d;
};

ParamDict::ParamDict()
    : d(new ParamDictPrivate)
{
    clear();
}

ParamDict::~ParamDict()
{
    delete d;
}

ParamDict::ParamDict(const ParamDict& rhs)
    : d(new ParamDictPrivate)
{
    for (int i = 0; i < NCNN_MAX_PARAM_COUNT; i++)
    {
        int type = rhs.d->params[i].type;
        d->params[i].type = type;
        if (type == 1 || type == 2 || type == 3)
        {
            d->params[i].i = rhs.d->params[i].i;
        }
        else // if (type == 4 || type == 5 || type == 6)
        {
            d->params[i].v = rhs.d->params[i].v;
        }
    }
}

ParamDict& ParamDict::operator=(const ParamDict& rhs)
{
    if (this == &rhs)
        return *this;

    for (int i = 0; i < NCNN_MAX_PARAM_COUNT; i++)
    {
        int type = rhs.d->params[i].type;
        d->params[i].type = type;
        if (type == 1 || type == 2 || type == 3)
        {
            d->params[i].i = rhs.d->params[i].i;
        }
        else // if (type == 4 || type == 5 || type == 6)
        {
            d->params[i].v = rhs.d->params[i].v;
        }
    }

    return *this;
}

int ParamDict::type(int id) const
{
    return d->params[id].type;
}

// TODO strict type check
int ParamDict::get(int id, int def) const
{
    return d->params[id].type ? d->params[id].i : def;
}

float ParamDict::get(int id, float def) const
{
    return d->params[id].type ? d->params[id].f : def;
}

ncnn::Mat ParamDict::get(int id, const ncnn::Mat& def) const
{
    return d->params[id].type ? d->params[id].v : def;
}

void ParamDict::set(int id, int i)
{
    d->params[id].type = 2;
    d->params[id].i = i;
}

void ParamDict::set(int id, float f)
{
    d->params[id].type = 3;
    d->params[id].f = f;
}

void ParamDict::set(int id, const ncnn::Mat& v)
{
    d->params[id].type = 4;
    d->params[id].v = v;
}

void ParamDict::clear()
{
    for (int i = 0; i < NCNN_MAX_PARAM_COUNT; i++)
    {
        d->params[i].type = 0;
        d->params[i].v = ncnn::Mat();
    }
}

static bool vstr_is_float(const char vstr[16])
{
    // look ahead for determine isfloat
    for (int j = 0; j < 16; j++)
    {
        if (vstr[j] == '\0')
            break;

        if (vstr[j] == '.' || tolower(vstr[j]) == 'e')
            return true;
    }

    return false;
}

static float vstr_to_float(const char vstr[16])
{
    double v = 0.0;

    const char* p = vstr;

    // sign
    bool sign = *p != '-';
    if (*p == '+' || *p == '-')
    {
        p++;
    }

    // digits before decimal point or exponent
    unsigned int v1 = 0;
    while (isdigit(*p))
    {
        v1 = v1 * 10 + (*p - '0');
        p++;
    }

    v = (double)v1;

    // digits after decimal point
    if (*p == '.')
    {
        p++;

        unsigned int pow10 = 1;
        unsigned int v2 = 0;

        while (isdigit(*p))
        {
            v2 = v2 * 10 + (*p - '0');
            pow10 *= 10;
            p++;
        }

        v += v2 / (double)pow10;
    }

    // exponent
    if (*p == 'e' || *p == 'E')
    {
        p++;

        // sign of exponent
        bool fact = *p != '-';
        if (*p == '+' || *p == '-')
        {
            p++;
        }

        // digits of exponent
        unsigned int expon = 0;
        while (isdigit(*p))
        {
            expon = expon * 10 + (*p - '0');
            p++;
        }

        double scale = 1.0;
        while (expon >= 8)
        {
            scale *= 1e8;
            expon -= 8;
        }
        while (expon > 0)
        {
            scale *= 10.0;
            expon -= 1;
        }

        v = fact ? v * scale : v / scale;
    }

    //     fprintf(stderr, "v = %f\n", v);
    return sign ? (float)v : (float)-v;
}

int ParamDict::load_param(const ncnn::DataReader& dr)
{
    clear();

    //     0=100 1=1.250000 -23303=5,0.1,0.2,0.4,0.8,1.0

    // parse each key=value pair
    int id = 0;
    while (dr.scan("%d=", &id) == 1)
    {
        bool is_array = id <= -23300;
        if (is_array)
        {
            id = -id - 23300;
        }

        if (id >= NCNN_MAX_PARAM_COUNT)
        {
            NCNN_LOGE("id < NCNN_MAX_PARAM_COUNT failed (id=%d, NCNN_MAX_PARAM_COUNT=%d)", id, NCNN_MAX_PARAM_COUNT);
            return -1;
        }

        if (is_array)
        {
            int len = 0;
            int nscan = dr.scan("%d", &len);
            if (nscan != 1)
            {
                NCNN_LOGE("ParamDict read array length failed");
                return -1;
            }

            d->params[id].v.create(len);

            for (int j = 0; j < len; j++)
            {
                char vstr[16];
                nscan = dr.scan(",%15[^,\n ]", vstr);
                if (nscan != 1)
                {
                    NCNN_LOGE("ParamDict read array element failed");
                    return -1;
                }

                bool is_float = vstr_is_float(vstr);

                if (is_float)
                {
                    float* ptr = d->params[id].v;
                    ptr[j] = vstr_to_float(vstr);
                }
                else
                {
                    int* ptr = d->params[id].v;
                    nscan = sscanf(vstr, "%d", &ptr[j]);
                    if (nscan != 1)
                    {
                        NCNN_LOGE("ParamDict parse array element failed");
                        return -1;
                    }
                }

                d->params[id].type = is_float ? 6 : 5;
            }
        }
        else
        {
            char vstr[16];
            int nscan = dr.scan("%15s", vstr);
            if (nscan != 1)
            {
                NCNN_LOGE("ParamDict read value failed");
                return -1;
            }

            bool is_float = vstr_is_float(vstr);

            if (is_float)
            {
                d->params[id].f = vstr_to_float(vstr);
            }
            else
            {
                nscan = sscanf(vstr, "%d", &d->params[id].i);
                if (nscan != 1)
                {
                    NCNN_LOGE("ParamDict parse value failed");
                    return -1;
                }
            }

            d->params[id].type = is_float ? 3 : 2;
        }
    }

    return 0;
}

class NetPrivate {
 public:
  NetPrivate(ncnn::Option &_opt);

  ncnn::Option &opt;

  std::vector<ncnn::Blob> blobs;
  std::vector<ncnn::Layer*> layers;
  std::vector<ncnn::custom_layer_registry_entry> custom_layer_registry;
};

NetPrivate::NetPrivate(ncnn::Option &_opt)
    :
    opt(_opt) {
}

class Net : public ncnn::Net {
 public:
  Net();
  virtual ~Net();

  int load_param(const char *protopath);
  int load_param(FILE *fp);
  int load_param(const ncnn::DataReader &dr);

  ncnn::Option opt;
  NetPrivate *d;

 protected:
  virtual int custom_layer_to_index(const char* type);
  virtual ncnn::Layer* create_custom_layer(const char* type);
  virtual ncnn::Layer* create_custom_layer(int index);
};

Net::Net() : d (new NetPrivate(opt)) {
}
Net::~Net() {
  delete d;
}

int Net::load_param(const char *protopath) {
  FILE *fp = fopen(protopath, "rb");
  if (!fp) {
    NCNN_LOGE("fopen %s failed", protopath);
    return -1;
  }

  int ret = load_param(fp);
  fclose(fp);
  return ret;
}

int Net::load_param(FILE *fp) {
  ncnn::DataReaderFromStdio dr(fp);
  return load_param(dr);
}

#if NCNN_STRING
int Net::load_param(const ncnn::DataReader &dr) {
#define SCAN_VALUE(fmt, v)                \
    if (dr.scan(fmt, &v) != 1)            \
    {                                     \
        NCNN_LOGE("parse " #v " failed"); \
        return -1;                        \
    }

  int magic = 0;
  SCAN_VALUE("%d", magic)
  // 开头关键字
  if (magic != 7767517) {
    NCNN_LOGE("param is too old, please regenerate");   // 看一蛤NCNN_LOG的使用
    return -1;
  }

  // parse
  int layer_count = 0;
  int blob_count = 0;
  SCAN_VALUE("%d", layer_count)
  SCAN_VALUE("%d", blob_count)
  if (layer_count <= 0 || blob_count <= 0) {
    NCNN_LOGE("invalid layer_count or blob_count");
    return -1;
  }
  d->layers.resize((size_t)layer_count);
  d->blobs.resize((size_t)blob_count);

  // 省略了NCNN_VULKAN相关内容
  ncnn::ParamDict pd;    // 直接使用，会说 int ncnn::ParamDict::load_param(const ncnn::DataReader&) is protected within this context

  int blob_index = 0;
  for (int i = 0; i < layer_count; i++)
  {
      char layer_type[256];
      char layer_name[256];
      int bottom_count = 0;
      int top_count = 0;
      SCAN_VALUE("%255s", layer_type)
      SCAN_VALUE("%255s", layer_name)
      SCAN_VALUE("%d", bottom_count)
      SCAN_VALUE("%d", top_count)

      ncnn::Layer* layer = ncnn::create_layer(layer_type);
      if (!layer)
      {
          layer = create_custom_layer(layer_type);
      }
      if (!layer)
      {
          NCNN_LOGE("layer %s not exists or registered", layer_type);
          clear();
          return -1;
      }

      if (layer->use_int8_inference)
      {
          // no int8 gpu or packing layout support yet
          opt.use_vulkan_compute = false;
          opt.use_packing_layout = false;
          opt.use_fp16_storage = false;
          opt.use_bf16_storage = false;
      }

#if NCNN_VULKAN
      if (opt.use_vulkan_compute)
          layer->vkdev = d->vkdev;
#endif // NCNN_VULKAN

      layer->type = std::string(layer_type);
      layer->name = std::string(layer_name);
      //         NCNN_LOGE("new layer %d %s", i, layer_name);

      layer->bottoms.resize(bottom_count);

      for (int j = 0; j < bottom_count; j++)
      {
          char bottom_name[256];
          SCAN_VALUE("%255s", bottom_name)

          int bottom_blob_index = find_blob_index_by_name(bottom_name);
          if (bottom_blob_index == -1)
          {
              ncnn::Blob& blob = d->blobs[blob_index];

              bottom_blob_index = blob_index;

              blob.name = std::string(bottom_name);
              //                 NCNN_LOGE("new blob %s", bottom_name);

              blob_index++;
          }

          ncnn::Blob& blob = d->blobs[bottom_blob_index];

          blob.consumer = i;

          layer->bottoms[j] = bottom_blob_index;
      }

      layer->tops.resize(top_count);
      for (int j = 0; j < top_count; j++)
      {
          ncnn::Blob& blob = d->blobs[blob_index];

          char blob_name[256];
          SCAN_VALUE("%255s", blob_name)

          blob.name = std::string(blob_name);
          //             NCNN_LOGE("new blob %s", blob_name);

          blob.producer = i;

          layer->tops[j] = blob_index;

          blob_index++;
      }


      // layer specific params
      int pdlr = pd.load_param(dr);
      if (pdlr != 0)
      {
          NCNN_LOGE("ParamDict load_param failed");
          continue;
      }

      // pull out top shape hints
      ncnn::Mat shape_hints = pd.get(30, ncnn::Mat());
      if (!shape_hints.empty())
      {
          const int* psh = shape_hints;
          for (int j = 0; j < top_count; j++)
          {
              ncnn::Blob& blob = d->blobs[layer->tops[j]];

              int dims = psh[0];
              if (dims == 1)
              {
                  blob.shape = ncnn::Mat(psh[1], (void*)0, 4u, 1);
              }
              if (dims == 2)
              {
                  blob.shape = ncnn::Mat(psh[1], psh[2], (void*)0, 4u, 1);
              }
              if (dims == 3)
              {
                  blob.shape = ncnn::Mat(psh[1], psh[2], psh[3], (void*)0, 4u, 1);
              }

              psh += 4;
          }
      }

      // set bottom and top shape hints
      layer->bottom_shapes.resize(bottom_count);
      for (int j = 0; j < bottom_count; j++)
      {
          layer->bottom_shapes[j] = d->blobs[layer->bottoms[j]].shape;
      }

      layer->top_shapes.resize(top_count);
      for (int j = 0; j < top_count; j++)
      {
          layer->top_shapes[j] = d->blobs[layer->tops[j]].shape;
      }

      int lr = layer->load_param(pd);  // 还得做一个将ncnn_M::ParamDict -> ncnn::ParamDict的工具
      /*
      if (lr != 0)
      {
          NCNN_LOGE("layer load_param failed");
          continue;
      }

      d->layers[i] = layer;
      */
  }

#undef SCAN_VALUE

  return 0;
}
#endif

int Net::custom_layer_to_index(const char* type) {
  return 0;
}
ncnn::Layer* Net::create_custom_layer(const char* type) {
  return nullptr;
}
ncnn::Layer* Net::create_custom_layer(int index) {
  return nullptr;
}



} // namespace ncnn_M

int main() {
  std::cout << "wtf" << std::endl;

  ncnn_M::Net net;
  int ret = net.load_param("../../ncnn_float32/mobilenet_v2_f32.param");
  std::cout << "net.load_param() -> " << ret << std::endl;

  return EXIT_SUCCESS;
}
```