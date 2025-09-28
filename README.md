TITANIC DATASET
-------------------------
Even though Titanic is a basic dataset, I wanted to do it. 
I learned many things from this small project.

from sklearn.model_selection import train_test_split, cross_val_score,GridSearchCV,StratifiedKFold
from sklearn.preprocessing import StandardScaler,MinMaxScaler,RobustScaler,LabelEncoder,OneHotEncoder,PowerTransformer,PolynomialFeatures
from sklearn.impute import SimpleImputer
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from sklearn.feature_selection import SelectKBest,chi2,f_classif
from sklearn.decomposition import PCA

#models
from sklearn.linear_model import LinearRegression,LogisticRegression,SGDClassifier
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from sklearn.svm import SVC
from sklearn.cluster import KMeans
from sklearn.neighbors import KNeighborsClassifier
from sklearn.tree import DecisionTreeClassifier
from sklearn.dummy import DummyClassifier

#boosting libs
# from xgboost import xgbClassifier
from lightgbm import LGBMClassifier

#model evaluation
from sklearn.metrics import accuracy_score,confusion_matrix,classification_report,roc_auc_score,roc_curve,average_precision_score,precision_score,recall_score,f1_score, log_loss, balanced_accuracy_score

#utility
import joblib
from tqdm import tqdm


I haven't done everything from this, but I have learned how to do it.

I feel like gridsearchcv's params_grid is one of the most confusing out there for me. 
I will tackle it.
